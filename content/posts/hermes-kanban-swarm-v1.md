---
title: "Kanban Swarm v1：从 `hermes kanban swarm` 到「根黑板 → 并行 worker → verifier → synthesizer」"
description: "Hermes Agent v1.0.3 的 Kanban Swarm v1 不是第二个调度器：四节点图、根卡上的 JSON 黑板、软校验门与幂等重跑，以及一次真实（串行）流程复盘。"
date: 2026-12-15
slug: "hermes-kanban-swarm-v1"
---

# Kanban Swarm v1：从 `hermes kanban swarm` 到「根黑板 → 并行 worker → verifier → synthesizer」

> 一张看板如何承载并行、校验与重跑——以及一次真实（但串行）流程复盘

## 引言：一张图之后

假设你要让三个 Agent 各做同一件事的一部分：一个调查失败域，一个画拓扑，一个写风险清单。三个任务同时开始，几天后都回复"完成"。你拿到三份文档，无法判断以哪一份为准，不知道谁改过根任务，也不知道还差哪一步。问题不在并行，而在状态：并行只是让多个执行体同时跑；真正难的是共享一份可解释、可重跑的状态。

本文解释的是一个具体方案：Hermes Agent v1.0.3 里 `hermes kanban swarm` 建出的四节点图——根黑板、并行 worker、verifier、synthesizer。它复用已有的 Kanban 内核，不建第二个调度器。四个关键词是图、黑板 JSON、校验门、幂等性。

先声明证据边界：本文的产品事实来自本机 v1.0.3 源码（`hermes_cli/kanban_swarm.py`，commit 0d1146454c1f）及同包的 parser、CLI 代码；官方文档（repo 内 `kanban.md`）的 `hermes kanban swarm` 示例用 `--workers`，而 v1.0.3 的参数是可重复的 `--worker`，所以本文的命令按 v1.0.3 写，输出未实测。文中 2026-12-15 的流程记录是串行 parent 链，不能当作 swarm 并行或加速的证据，本文也不声称实测过并行。

## 一、Swarm v1 的设计立场：不是第二个调度器

### 1.1 薄封装意味着什么

`kanban_swarm.py` 只有 300 行，提供 `create_swarm`、`SwarmCreated`、`SwarmWorkerSpec`、`post_blackboard_update`、`latest_blackboard`、`parse_worker_arg` 这些库函数；CLI 解析在 `kanban.py` 和 `kanban_parser.py` 里。这一点很重要：一个"第二个调度器"的典型代价是第二套状态——任务表、事件表、看板、通知、斜杠命令、派发逻辑各一份，新功能要修两处，故障要排两处。Swarm 把图写进已有的任务行和评论行：根卡、worker、verifier、synthesizer 都是任务，黑板是根卡上的结构化评论。于是 dispatcher、看板、通知和斜杠命令继续按既有方式工作，代价是把可读性交给"解析评论"。

### 1.2 四张卡的分工

**root** 是编排与审计锚点：创建时 `blocked`，在同一写事务里、所有卡与拓扑评论写完后 CAS（compare-and-swap，比较交换）到 `done`，正文写明"立刻完成以便并行 worker 开始，同时仍是共享黑板与审计锚点"。它不做具体工作，持有拓扑与目标。

**worker** 是并行专项：`parents=[root]`，互不为 parent，谁也不等谁。任务正文除了说明，还有一段 Swarm protocol，告诉 agent 根卡 id、机器可读事实放 completion metadata、跨 worker 笔记放根卡评论。

**verifier**（校验者）是门：`parents` 是全部 worker，skills 只有 `requesting-code-review`——这是提示，不是状态机改装。

**synthesizer** 是汇编：`parents=[verifier]`，正文写"Do not start until the verifier has passed the gate"，skills 是 `humanizer`。

### 1.3 一个易误读点

源码 docstring 画的图是 root → workers、root → verifier、verifier → synthesizer；代码里 verifier 的 parents 是 worker 列表，synthesizer 挂 verifier。所以 verifier 挂在 workers 下面，不挂 root。这是示意图与代码不一致的例子：写和评审时以代码为准，图只作辅助。理由不止是纠正一张图——依赖写错，图会变成串行（worker 互为 parent）或失控并行（verifier 只挂一个 worker）。

## 二、图：根黑板 → 并行 worker → verifier → synthesizer

### 2.1 拓扑与依赖

```
[root: blocked -> done（创建事务内 CAS）]
  ├─ worker A（parents=[root]）     并行
  ├─ worker B（parents=[root]）     并行
  └─ verifier（parents=[A, B]）     等全部 worker done
        └─ synthesizer（parents=[verifier]）  等 verifier done
```

提交前的快照是：root=blocked，worker/verifier/synthesizer 都因 parent 未 done 处于 `todo`（worker 的 `dependency_wait` 事件会记录这条等待）。提交并完成 CAS 后，root=done，但此时还没跑 `recompute_ready`，worker 仍是 `todo`；`recompute_ready` 把 worker 提到 `ready`，verifier/synthesizer 仍是 `todo`（它们的父节点还没全部 done）。`ready` 只是调度可见的状态，不是"已经开始"。

为什么重要：依赖图是并行范围的唯一说明。worker 之间没有边，才可能同时跑；verifier 有 N 条入边（全部 worker），synthesizer 有 1 条。任何一处写错，结果要么是串行，要么是"没有校验的并行"。所以要设计的不是"并行几个"，而是"每个下游的入边完整"。

### 2.2 根卡为什么"完成"

Kanban 的推进规则是"父卡 done 才提升子卡"。根卡保持 blocked 时 workers 会一直 todo，图无法启动。所以根卡在同一事务里从 blocked 改成 done：这不是结束协作，而是打开调度。共享控制在评论，调度控制在状态。两者混在一起，就会误以为"根卡已完成＝黑板已读完"；其实根卡 done 后仍能收评论，worker 也能往根卡写协调笔记。根卡的 done 只说明它不再是父任务的未完成项。

顺带一个容易被忽略的细节：根卡 done 会生成一个 0 时长的 run（metadata 含 `kind=kanban_swarm_v1`、`goal`、`worker_count`）和一条 `completed` 事件，这是审计锚点，不是工作产物。

### 2.3 门的形状

verifier 的前提是"全部 worker done"：父卡全部 done 才 promote；synthesizer 的前提是 verifier done。中间没有"部分完成"节点。worker 挂起或失败时，verifier 长期 `todo`，synthesizer 不会开始——这既是安全（不会合成一半），也是等待（不会自动收敛）。所以并行图的失败处理不能期待调度器自动补，必须由 worker/verifier 侧显式处理。

## 三、黑板：把状态放回评论

### 3.1 为什么不另建 blackboard 表或服务

状态已经在 `task_comments`/`task_events` 里了。另建一张黑板表或一个服务，会带来一整套新问题：谁能读、怎么同步、看板和通知怎么显示、卡关闭时黑板怎么归档。复用评论的代价是：读黑板要解析文本，不能依赖 schema。你省了一套基础设施，付的是"格式约定"的维护成本。

### 3.2 格式与规则

前缀 `[swarm:blackboard] `，后面是 JSON `{"key": ..., "value": ...}`。`post_blackboard_update` 追加一条新评论（不编辑旧评论），序列化时按 key 排序。读取 `latest_blackboard` 按评论时间升序遍历：同 key 后值覆盖；`_authors[key]` 记最后写入者；JSON 解码失败或 key 缺失/非字符串时静默跳过；value 不做类型/结构校验。

创建时写的 topology value 只有这些字段：`root_id`、`worker_ids`、`verifier_id`、`synthesizer_id`、`goal`（`_authors` 是读取时合成的，不在 value 里）。示例：

```
[swarm:blackboard] {"goal":"...","root_id":"t_root","synthesizer_id":"t_s","verifier_id":"t_v","worker_ids":["t_a","t_b"]}
```

读取时会再得到 `"_authors": {"topology": "<作者>"}`。注意这不是运行时校验：topology 值是 dict、`worker_ids` 非空、`verifier_id`/`synthesizer_id` 存在，才算"可恢复"；否则代码会继续创建一组卡并覆盖 topology 键。

三条边界：一是时间戳粒度若是整秒，同一秒内连续写同一个 key 时"最后一个"可能不可预测；二是静默跳过只覆盖 JSON 解码失败和 key 缺失/非字符串，垃圾评论不会报错、读取结果可能缺 key——但外层若是合法非对象（比如数组），`payload.get` 会抛 `AttributeError`，读取直接中断，而不是静默跳过；三是 value 可以是任意 JSON，消费方要自己防御。

为什么重要：黑板是并行下共享状态的唯一载体，其可靠性直接决定并行结果能否被解释。没有 schema 的代价是，消费方必须写防御，流程约定也必须写明"topology 必须是完整 dict"。

### 3.3 两条记录通道

completion metadata 放机器可读事实（给下游/审阅者），root 评论放跨 worker 协调笔记（给同图其他卡）。避免两边各写一套、互相矛盾。verifier 正文要求"证据足够才 complete，metadata 含 `{"gate": "pass"}`；否则 block 并列出缺失工作"——这条属于 verifier 卡的正文，不属于黑板。

## 四、校验门：约定的门，软约束的验证

### 4.1 门的写法与失败路径

verifier 卡的正文写死了这条规则：证据不足就 block，列出确切缺失的工作；证据足够才 complete，并带 metadata `{"gate": "pass"}`。block 的后果由 Kanban 状态机决定：卡不会进入合成，缺失清单保留。complete 的后果是反过来：synthesizer 可以开始。

### 4.2 代码层面：没有 gate 校验

`kanban_swarm.py` 里 "gate" 只出现在 verifier/synthesizer 的任务正文字符串中；在 `kanban_swarm.py` 与 `kanban_db.py` 的检索里，没有读取 run metadata 里 `gate` 的代码。verifier 是普通卡，skills 只是带工具/提示。所以这是"约定的门"，不是"强制的门"。代价很具体：verifier 可能不写 metadata 却 complete，流程会走到 synthesizer——门失效，看板上也看不出"该 block 却没 block"。

### 4.3 代价与替代

多一轮，等待变长。软门依赖模型遵守，加上人/CI 复核。要变成强约束，必须在代码里读取 metadata、在路由或钩子里拦截、或在 CI 里校验——v1.0.3 没有这些。实操上可以给 verifier 一个明确的 block 义务（列出缺失工作），并规定谁来 unblock/修；"谁来"是流程设计问题，不是这个工具能替你决定的。

## 五、幂等与原子性：重跑为什么安全

### 5.1 单事务 + CAS

新建图时，`create_swarm` 整体在 `write_txn`（BEGIN IMMEDIATE）内：建 root（blocked）→ 建 worker/verifier/synthesizer（此时 root 仍 blocked，worker 因此是 `todo` 并带 `dependency_wait` 事件）→ 写 topology 评论 → 若 root 仍 blocked 就 `_activate_root_inline`（UPDATE ... WHERE id=? AND status='blocked'，rowcount 必须为 1；若为 0 则返回 False，`create_swarm` 抛 `RuntimeError`）→ 提交。也就是说 CAS 是整张图写完的最后一步，不是第二步。任一环节失败（包括 CAS 影响 0 行而抛 `RuntimeError`）整事务回滚，结果是"整张图不存在"，不是半张图。提交后才调 `recompute_ready` 和 `kanban_task_completed` 钩子；钩子是 best-effort，异常被吞，所以钩子失败不会回滚，但外部观察者可能看不到事件。边界是：原子性只覆盖"建图"；提交后 `recompute` 若抛错，卡已经存在，CLI 可能仍报错，不能把"命令成功"当唯一的持久化证明。

### 5.2 幂等键 + 拓扑恢复

`idempotency_key`（幂等键）只给 root。`create_task` 在写事务前查 `SELECT id FROM tasks WHERE idempotency_key=? AND status!='archived' ORDER BY created_at DESC LIMIT 1`，命中返回该 id。回到 `create_swarm`：读根卡黑板的 topology，只有 value 是 dict、`worker_ids` 非空、`verifier_id`/`synthesizer_id` 都存在，才原样返回同一组 id、不新增卡；否则继续创建并覆盖 topology。所以幂等只在"同一键 + 完整拓扑"下成立。部分记录不算完成，代价是可能出现两组卡共一个根，而不是报错。

另一个边界：这个 key 对任何任务类型都成立。若别的卡抢了同 key，`create_swarm` 会把"根"当成那个已有卡；它不 blocked 就不会走 CAS。若那张卡没有完整 topology（不是 dict、`worker_ids` 为空或 `verifier_id`/`synthesizer_id` 缺或为空），`create_swarm` 仍会在它下面补 worker/verifier/synthesizer 并写 topology；若它恰好有完整 topology，`_create_swarm_uncommitted` 会提前返回，把它当作已有 swarm、一个卡都不加。后一种看起来"幂等"，但实际是把别人的卡当根；前一种会留下两组卡共一个根。这是源码可推的行为，值得当成警告，而不是当成拒绝。

### 5.3 三个边界

一，`SwarmCreated` 只有 `root_id`/`worker_ids`/`verifier_id`/`synthesizer_id`，没有 `created`/`replayed` 字段，JSON 输出也是这 4 个键；调用方无法从返回值判断新建还是复放。正常重放（根已 done）时 `activated=False`，不调 `recompute_ready`、不发生命周期钩子，所以不会重复触发完成事件——但你看不出是 replay。反过来，若被当根的卡仍是 `blocked`（例如被人工改回），`create_swarm` 会走 CAS、调 `recompute_ready` 并发钩子；这不是"纯复放"。

二，只有拓扑完整才视为已存在；三，没有 TTL/过期/重开：根卡 done 后不会自动重开；根被归档后，幂等查询会排除 archived，可能新建根。所以幂等不是"永不重复"，而是"在根可定位且拓扑完整时，重复调用不新增卡"。这也是为什么重跑安全要先确认"根是否可定位"，再谈"并行能否加速"。

## 六、一次真实复盘：串行链、dry-run 发布，以及"能不能说明并行"

### 6.1 2026-12-15 的串行流程

记录（`context.md`，只用其中事实）：本地 Hermes v1.0.3（2026.9.24，commit 0d1146454c1f），board `blog`，run_id `kanban-multi-agent-v3`，主题"为什么 Hermes Kanban 适合多 Agent 协作"。5 张卡全部 done：

| 卡片 | 角色 | 状态 | 已记录耗时 | 产物 |
| --- | --- | --- | --- | --- |
| t_861ac6bf | orchestrator | done | 1m 20s | brief.md（4,466 字符，中文 2,650） |
| t_182c31cc | researcher | done | 4m | research.md（11,511 字符，中文 2,466） |
| t_01649011 | writer | done | 未逐卡记录 | draft.md（10,745 字符，中文 4,267） |
| t_022906e6 | reviewer | done | 未逐卡记录 | review.md（4,659 字符，结论 APPROVED（修订后），10 项问题）+ final.md（11,071 字符，中文 4,388） |
| t_d056b51a | publisher | done | 未逐卡记录 | dry-run 提交 d8e9d39，未 push；远程 HEAD 50f17ec |

未记录的耗时一律写"未记录"，不补齐。发布为 dry-run（commit 但不 push），所以该流程的文章尚未进入远程 main。本卡是之后的新卡，不在这张表里。

能说明：看板能承载"编排 → 调研 → 撰写 → 审校 → 发布"的串行责任链，卡片的角色/状态/产物/字符数可追溯；reviewer 留下 10 项问题、修订后 APPROVED；dry-run 发布可控（commit 不 push）。

### 6.2 可复制的最小命令（v1.0.3 形式）

```
hermes kanban --board blog swarm "Design a multi-region failover plan" \
  --worker "researcher:Map failure domains" \
  --worker "architect:Propose topology" \
  --verifier reviewer \
  --synthesizer writer \
  --idempotency-key blog-failover-v1 \
  --json
```

预期（源码推断，未实跑）：打印 4 键 JSON（`root_id`/`worker_ids`/`verifier_id`/`synthesizer_id`），或非 JSON 时打印 root、worker、verifier、synthesizer 四行；建 5 张卡（root + 2 workers + verifier + synthesizer），root 已 done 并带 0 时长 run 与 `completed` 事件，workers `ready`，verifier/synthesizer `todo`。重复同一 `--idempotency-key` 时，在拓扑完整的前提下返回同一组 id、不新增卡。

参数有两个陷阱。其一，`--worker` 格式是 `profile:title[:skill,skill]`，用 `split(":", 2)` 解析，body 就是 title；标题含 `:` 会被误切（`blog:Write: doc` 会变 profile=blog、title=Write、skills=["doc"]）。其二，`--workers`（逗号列表）不是 v1.0.3 的参数，parser 只定义 `--worker`；未实际跑 argparse，"会报未知参数"是推断，官方文档（repo 内 `kanban.md`）的示例不当作 v1.0.3 命令。

读黑板/拓扑没有专用命令，靠 `show`：

```
hermes kanban --board blog show <root_id>
```

`show` 会打印该卡的 comments，`[swarm:blackboard]` 那行就在其中（源码 `kanban.py` 的 show 分支）。收尾是概念步骤：

```
hermes kanban --board blog complete <worker_id> --result "<产物与结论>"
hermes kanban --board blog complete <verifier_id> --result "<审查结论>" --metadata '{"gate":"pass"}'
hermes kanban --board blog complete <synthesizer_id> --result "<最终交付>"
```

`--metadata` 存到关闭的 run（parser 帮助），但没有代码读取 `gate`，这仍是约定。若卡正在 running 且他人持有 claim，可能需要 `--force` 覆盖 live-claim 护栏（parser 帮助有该项）。以上命令与输出未实跑。

### 6.3 能说明/不能说明

能说明：看板如何承载编排、审查与复盘；四个角色的责任可以分开，审查留下问题、修订后通过，发布可以 dry-run 控制。

不能说明：swarm 并行、加速、吞吐或幂等重放。该记录是串行 parent 链（编排→调研→撰写→审校→发布），没有 4 节点图、没有 verifier/synthesizer、没有幂等键；不能推出"串行比/并行更快"，也不能把它当 swarm 实证。

从串行改 parent 关系的最小路径：兄弟（worker）之间不要互设 parent，只各自挂 root；verifier 的 parents = 全部 worker；synthesizer 的 parents = [verifier]。这是结构变化，不是调参；并行是否带来收益，要另有可测的负载，而这条记录没有。

## 结语：图是骨架，黑板是状态，门是约定，幂等是重试的前提

四个判断标准：能否画清依赖（每个下游的入边完整）？能否回答"什么算完成"（是状态 done，还是 metadata 里的 gate）？能否说清门是否强制（是约定还是代码校验）？能否安全重跑（同一键 + 根可定位 + 拓扑完整）？先保证重跑安全，再谈并行；顺序反了，加速只是把不确定性放大。