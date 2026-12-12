# Brainstorming Intent Continuity

[English](README.md)

**稳定版 [BIC 0.3.0](CHANGELOG.md#030---2026-12-12)**

BIC 0.3.0 适配 **Superpowers 7.1.0**。短任务也能沿用已确认的限制，项目设计交给独立读者检查，
旧格式记录在迁移前受到快照写入保护。参阅[更新方法](#更新已有安装)和[兼容性证据](#兼容性)。

Brainstorming Intent Continuity（BIC）是一个与
[Superpowers](https://github.com/obra/superpowers) Brainstorming 显式配对使用的
Codex companion Skill。

它用于保存 Brainstorming 中真正承重的语义——已经批准的决定、明确拒绝的方向、关键理由、
可观察的验证方式和重要边界条件——但不会复制整段对话，也不要求 Brainstorming 必须继续进入
spec 或 implementation plan。

**BIC 以外挂形式协作，保留 Superpowers / Brainstorming 的原生流程。**

它不接管探索、设计、审批或适用时的 spec 生成，也不新增流程阶段或审批门槛。
它为后续设计与执行提供已对齐的意图和理由，帮助减少信息遗漏与任务偏移。

BIC 是由社区维护的独立 companion。它不内置、不 fork、也不修改 Superpowers，并非
Superpowers 官方组件。

BIC 是可选的。短任务或原生项目材料已经足以保留所需意图与理由时，可以不启用 BIC。
既存 BIC 记录仍可作为参考只读消费，无需启动新的记录写会话。

## 为什么需要它

Brainstorming 本来就是探索性的。一项真正可靠的设计，往往是在反复表达、修改、拒绝替代
方案、分析反例和逐渐澄清的过程中形成的。

当这段讨论后来被压缩为总结、handoff、spec、plan、implementation task 或 review 时，
一些最关键的含义可能消失：

- 保留了最后的决定，却丢失了作出决定的原因；
- 已经拒绝的方向在后续阶段重新变得“可选”；
- 一个具体行为被压缩成含义模糊的概念；
- edge case 没有进入实现或验证；
- 长任务或上下文压缩削弱了早期已经达成的对齐；
- Brainstorming 根本没有继续进入 spec 或 plan，已形成的理解因而没有持久化落点。

BIC 在真正发生语义变化时，维护一份小型、项目自有的连续性记录。它不是第二套开发
工作流，也不是聊天 transcript archive。

## 核心模型

BIC 将信息分为三层：

| 层级 | 保存位置 | 含义 |
| --- | --- | --- |
| 探索过程 | Chat | 替代方案、草稿、重复表达和尚未完成的推理 |
| 当前意图 | `current.md` | 当前有效的目标、决定、禁止项、理由、验证方式、边界条件和开放问题 |
| 意图历史 | `history.md` | 已拒绝或已被替代的方向、原因、关键转折和重要反例 |

普通 intent record 有一对活动 Markdown 正文和两张同步更新的 Mermaid 图：

- `current.md` 包含 **Current Intent Map**；
- `history.md` 包含 **Evolution Map**。

文字章节始终是语义权威。Mermaid diagram 只是同一结构的可视化投影，帮助人更快理解和
检查。

负责当前根任务的 Codex agent（下文称 root controller）负责保证每张图与文字在语义上
同步。`bic.py` 验证的是必需结构和 fenced block，而不是 diagram 的含义。

一个实用判断标准是：

> 如果这项含义日后被改变，会使人合理地认为最终结果已经不同于 Brainstorming 中达成的
> 共识，那么它就应该进入连续性记录。

## 安装

Superpowers 需要单独安装。

先将本仓库添加为 Codex plugin marketplace：

```bash
codex plugin marketplace add GentleJinqi/Brainstorming-Intent-Continuity
```

然后安装插件：

```bash
codex plugin add brainstorming-intent-continuity@gentlejinqi-bic
```

安装后请新建一个 Codex 任务，使 Skill 能够进入新任务的上下文。

Codex APP 中的插件开关只控制 BIC 是否可用，并不代表 BIC 会自动运行。切换开关后，请
新建任务，以获得清晰的激活边界。

卸载命令为：

```bash
codex plugin remove brainstorming-intent-continuity@gentlejinqi-bic
```

卸载插件不会删除已经属于各个项目的 `.brainstorming-intent/` 记录。

### 更新已有安装

**正在使用 0.2.3 和 schema 1 的项目**在获准[显式迁移](#显式迁移-schema-1)之前，
请勿运行 `commit-snapshot`。旧版命令可能更改待提交标记并提交尚未迁移的记录。

已有 schema 2 项目无需迁移；schema 1 写入仍需该项目明确授权迁移。插件更新不会迁移
记录。完整变化与限制见 [CHANGELOG.md](CHANGELOG.md)。

如果 Codex 尚未配置 `gentlejinqi-bic` 市场，请先按[安装步骤](#安装)操作，
然后跳到下方的版本检查。

从较早 BIC 版本升级时，先刷新已经配置的 marketplace：

```bash
codex plugin marketplace upgrade gentlejinqi-bic
```

如果市场刷新失败，请停止更新并保留当前已安装版本。刷新成功后，先检查已安装版本和启用状态。

```bash
codex plugin list --marketplace gentlejinqi-bic --json
```

在结果中找到 `brainstorming-intent-continuity@gentlejinqi-bic`。

- 已安装 `0.3.0` 时跳过重装。若未启用，请在 Codex 中启用后再次检查。
- 市场中有 BIC 但尚未安装时，请使用[安装步骤](#安装)中的插件添加命令。
- **只有刷新后仍是旧版时才考虑重装**。请先确认市场来自
  [GentleJinqi/Brainstorming-Intent-Continuity](https://github.com/GentleJinqi/Brainstorming-Intent-Continuity)，
  并且提供 `0.3.0`，再执行下面的命令。无法确认来源或版本时，保留现有安装。

```bash
codex plugin remove brainstorming-intent-continuity@gentlejinqi-bic
codex plugin add brainstorming-intent-continuity@gentlejinqi-bic
```

安装或重装后，再执行上方的版本检查，确认已安装并启用 BIC `0.3.0` 后再使用。

更新后请新建一个 Codex 任务。要使用 BIC，请按下节说明
[显式调用两个 Skill](#开始一次启用连续性的-brainstorming) 并核对配对状态。仅新建任务不会启用 BIC。
更新插件不会删除项目自有的 `.brainstorming-intent/` 记录。

## 开始一次启用连续性的 Brainstorming

在一次根 Brainstorming 任务开始时，或显式重启这条根 Brainstorming 流程时，调用这两个
Skill：

```text
$superpowers:brainstorming
$brainstorming-intent-continuity:brainstorming-intent-continuity
```

Codex 会把插件提供的 Skill 命名为 `plugin-name:skill-name`。本插件的插件名和
Skill 名都是 `brainstorming-intent-continuity`，因此这里的重复是有意的。

两个 Skill 均已结构化加载、且激活回合未处理语义事件时，确认信息为：

```text
BIC armed — explicit session mode; no project record exists until a semantic event.
```

如果激活回合还处理了语义事件，应按已有权限处理，在结尾给出一份如实合并的激活/更新
回执，反映实际结果与记录状态。不要先单独给出 armed 回执，也不要在记录已经创建后仍使用
“尚无记录”的措辞。

如果 Codex 已加载 BIC、但遗漏了 Superpowers Brainstorming，BIC 会 fail closed，并要求您
在下一 turn 单独调用 `$superpowers:brainstorming`。如果 BIC 本身未结构化加载，则在下一
turn 单独调用插件限定名 BIC Skill。仅加载 Skill 不创建项目状态。两个 Skill 已实际结构化
加载且已有权限允许时，依赖激活的工作即可继续；可见回执只报告状态，本身不建立激活事实，
也不是继续工作的前置条件。

partial activation 只暂停依赖激活的 Brainstorming/BIC 工作，不吸收该阶段的语义内容；
同一 turn 中不依赖激活的已授权工作可以继续。缺失的 Skill 加载成功后，
连续性默认从该 turn 开始，采用 forward-only。若要恢复旧任务或 partial turn 中的含义，先
给出一份简短的 controlled bootstrap 重建，并且只有在用户明确确认后才能写入；不得把任务
历史自动当成回填来源。

在呈现这份 controlled bootstrap 重建前，先检查适用的原生项目权威，并将重建内容与其协调一致。
原生权威优先决定项目状态、来源路由、生命周期、证据、权限和写入资格，以及 recovered
Task history 与 BIC 默认值之上的 handoff ownership；BIC 不得覆盖该权威。若该权威禁止记录或写入，则不得 apply；只能在完成协调后再取得用户确认。

每段连续的根讨论调用一次即可。同一轮讨论中重复调用时，应继续使用已经 armed 的候选意图
或现有 record，而不是创建重复记录。

只调用 Superpowers Brainstorming 不会启动 BIC 记录写会话；原生 spec、plan 和执行账本
仍可使用。引用 Skill 名称、粘贴文档、普通 prompt 文本匹配或隐式 hook 都不会激活 BIC。

## 整体工作方式

[Superpowers 7.1.0](https://github.com/obra/superpowers/blob/v7.1.0/skills/brainstorming/SKILL.md)
决定任务需要多少设计与计划工作。启用 BIC 时，**主控在第一次依赖某项约定进行提问、
判断或操作之前**就要考虑其原文，直接完成的短任务也一样。按约定使用当前正文与历史，
或指定的保存版，并纳入适用订正。上下文中已有的同版原文可以复用。没有关联就不猜测相似记录。

| 用户看到或授权的内容 | 后续工作 |
| --- | --- |
| 明确的小任务，或缺省选项显然的独立单文件工具 | 原生流程允许时直接完成并说明默认选择。仍有重要选择时先处理。 |
| 用户点名讨论，仍有影响结果的选择 | 由用户决定。仅选择方向时，尚未展示的设计仍待批准。 |
| 用户看到了全部实际改动并同意 | 只执行已展示的修改，无需另写 spec 或 plan。范围扩大时重新判断。 |
| 首次回复完整展示了短设计，用户按原样批准 | 如实写下短设计，进入计划。短设计跳过项目级独立检查。 |
| 用户同意一次性试验 | 授权只覆盖试验。保留产物属于新请求。 |
| 用户要求跳过提问 | 在已有授权内继续工作，未结束的讨论保持原状态。 |

计划、执行账本和审批由原生流程负责。BIC 提供已约定的输入并记录实质变化。

```mermaid
flowchart TD
    subgraph Native["原生流程"]
        A["Superpowers Brainstorming<br/>澄清选择或直接处理"]
        B["同一份原生 SPEC<br/>短设计或项目设计"]
        C["计划与执行<br/>适用且已获授权时"]
        D["交付已授权改动<br/>不额外生成 SPEC"]
        A -->|"需要 SPEC 时"| B
        B --> C
        A -->|"无需 SPEC"| D
    end

    subgraph BIC["BIC · 连续性参考"]
        R["current.md · 当前有效意图<br/>history.md · 理由与修订历史<br/>包括已拒绝方向<br/>约定的已保存输入<br/>（适用时）"]
    end

    R -.->|"首次依赖前<br/>考虑已约定的输入"| A
    R -.->|"在同一次设计中<br/>考虑约定输入"| B
    A -.->|"实质意图变化：<br/>root 更新 current/history"| R
```

实线表示原生流程的承接，虚线表示参考或记录更新关系，不代表阶段或审批门槛。
root 必须在原生探索和设计中实际考虑已约定、适用的 BIC 意图与理由；需要 spec 时，
将相关要求写入同一份 spec。这不要求每一步重读完整历史或写入 revision。获授权的意图
变化应在依赖该变化的工作之前更新到 current/history。BIC 的整轮结束确认不阻断已获
授权的原生工作。

仅仅 armed 不会写入任何项目文件。普通探索不创建持久 BIC 记录；已获授权的原生草稿仍可
写在当前项目内。

BIC 处于 armed 状态时，只有 root controller 识别并应用了第一项承重语义事件，才会按需
创建记录，例如：

- 会改变结果的批准或拒绝；
- 对既有方向的修改或替代；
- 已接受的重要 non-goal、反例或 edge case；
- 一个重要 open question 被创建或解决。

根 controller 识别语义 delta。当用户已经明确表达选择或拒绝时，它直接使用现有授权；
只有含义存在实质歧义时才询问一次。确定性 helper script 只负责验证和写入 controller 提供
的内容，它不会自行解释或总结对话。

主控要区分用户决定、默认选择、自己的理解和读者提出的问题。实质未决事项保持开放。
用户纠正后，当前意图用新决定替换已失效方向，必要时将旧理由留在历史中。
调用技能、切换方法、委派或预期上下文压缩本身都不会改变意图。

每个真正使用 BIC 的用户回合都显示一次简短、真实的状态，默认放在回复结尾。首次
armed/not-armed 回执或更新回执可以同时满足这一要求，不对每条进度消息重复播报。续用但
没有记录变化时，可显示：`BIC 正在使用；本回合无记录更新。` 暂停、结束、仅作参考、配对
不完整或状态不确定时，表达实际状态，不宣称正在记录。读取已结束记录不会重新激活它。

视觉邀请需要独立发送。回执放在同一回合的另一条消息中，若界面只允许一条消息，
就等到下次允许回复时一并说明先前和当前状态。以用户的文字反馈为准，单独点击不代表批准。
用户接受视觉辅助后，用 `--project-dir` 指向本次使用所在的项目根目录。

成功更新后，将状态与实际返回的 record/revision、一句 semantic delta，以及真实验证和
`commit_pending` 状态合并。第一次创建还会显示一次两个精确路径；后续 revision 除非用户
要求或正在 handoff，否则不重复整份 record。显示状态不是语义事件，不触发读取、status
命令、写入、验证、保存、绑定、重复调用 Skill 或结束询问。复用已知会话状态；可见回执本身
不是激活成功的证据。

## 一个结果对应一轮讨论

一个 record ID 跟随一个可以交付并结束的讨论结果，不对应整个产品、Codex 任务、主题词或
文件长度。同一结果的细化保持原 ID；跨任务延续时需要交接写入归属。独立结果在发生自己的
语义事件后使用新 ID，这不会使旧轮自动结束。

完整约定结果到达可审阅的终点且允许提问时，主控明确询问本轮问题是否已充分回答、
结果能否交付并结束本轮，随后取得用户肯定答复。一条消息、revision、局部
批准或中间产物本身不能证明到达这个终点。若 spec 属于约定结果，先完成相应工作再提出结束；纯讨论
结果也可以结束，不必生成 spec 或 plan。感谢、沉默、切换任务、已有 spec 或 revision
数量都不能替代明确结束确认。

缺少结束确认会使本轮保持 open，但本身不禁止在该审阅点询问结束。应把缺少确认记为
当前状态，不把它改写为 BIC 或原生材料中的禁止条款；用户实际提出的推迟、暂停或停止
仍须保留。用户要求跳过提问的指示有效期间，暂缓结束询问。该指示本身不会结束或取消本轮。

`end` 更新把结束确认记为新 revision，并在同一次发布中保存该版原文。结束不授予后继工作
权限。BIC 保持 open 不阻断已获授权的原生讨论、起草、审阅、计划或执行，这些工作仍服从
真实依赖和权限。若原生批准与结束针对同一完整结果，可在一个问题中明确请求两者。用户
要求继续或推迟结束时，继续相关工作，不在每个回合重复询问；按用户指定时机，或在完整
结果实质推进至可审阅终点后再问。

用户明确暂停、取消或结束时，停止相应讨论工作。暂停保留未完成结果；取消和替代各自记录
真实状态，替代还记录后继关系。没有后续活动不代表
任何一种状态。下游阅读或实施不会重开轮次；若执行偏离未改变的已批准设计，修复执行即可。
只有已结束承诺出现具体实质缺陷时才有限重开，指出原承诺与受影响范围，保留已确认版本和
未受影响结论，并在修订后再次取得结束确认。

## 项目内的记录结构

第一次成功写入后，项目中会创建：

```text
.brainstorming-intent/
├── manifest.json
└── records/BIC-0001/slots/a/
    ├── current.md
    └── history.md
```

`manifest.json` 选择活动正文，并记录稳定 ID、revision、轮次事实、已保存版本、登记的
附属正文与订正，以及待处理的 Git 状态。它不保存聊天 transcript。后续更新至多轮换 `a`、
`b` 两组工作 slot；非活动 slot 不是已经保存的历史版本。

仅在需要时才增加：`versions/BIC-0001/rN/` 保存 current/history 原文及版本描述，
`parts/BIC-0001/DIGEST.md` 保存历史分卷或有效主题，`session-bindings.json` 保存会话
关联。普通 revision 不逐版复制，也不预建空存档索引。writer 在项目锁内通过 manifest
发布一个完整 revision；reader 在共享锁内取得同版身份和正文。

所有生成的草稿、临时输出、记录、附属正文、保存版本和绑定，都属于使用 BIC 的项目。
生成文件前声明位置，临时工作使用该项目的 `.tmp/`，并把边界传递给获准使用的代理和工具。
路径解析后也必须位于项目内。固定 Markdown 结构、完整 CLI 与 JSON 契约见
[record-format.md](plugins/brainstorming-intent-continuity/skills/brainstorming-intent-continuity/references/record-format.md)。
普通更新只需读取固定 Markdown 和适用的 CLI/JSON 章节；生命周期、parts/corrections、
binding/snapshot、migration 与 helper 细节在实际操作需要时展开。准确内容已经在上下文
中时，不因阶段切换重复读取。

## 两个文件、两张图

下面是完全虚构的合成示例，不包含任何真实项目数据。

### Current Intent Map

假设一个团队正在设计每日摘要通知。当前有效设计是：通知只能由用户主动开启，每天发送一封
邮件，并按照用户选择的本地时间发送。

它在 `current.md` 中的投影可以是：

```mermaid
flowchart TD
    G["目标：提供有用的每日摘要通知"]
    D1["已批准：仅由用户主动开启"]
    D2["已批准：每天一封邮件"]
    D3["已批准：用户选择本地发送时间"]
    P1["禁止：默认开启通知"]
    P2["禁止：发送实时推送通知"]
    V1["验证：新账户默认关闭"]
    V2["验证：时区 integration test"]
    E1["边界条件：夏令时切换"]

    G --> D1
    G --> D2
    G --> D3
    D1 --> P1
    D2 --> P2
    D1 --> V1
    D3 --> V2
    D3 --> E1
```

`current.md` 只保留当前有效的含义。决定被替代时，替换失效的有效表述，并在同次写作或
审阅中修复原生 spec 的受影响段落；不能只追加新决定而保留相冲突的旧要求。普通执行状态
留在原生任务状态中，除非它改变了约定意图，或有明确消费者需要将它写入记录。

### Evolution Map

已拒绝和已被替代的含义，会连同改变原因一起进入 `history.md`。

对应的历史投影可以是：

```mermaid
flowchart LR
    A["默认开启的实时推送"]
    B["用户主动开启、按固定 UTC 时间发送的每日邮件"]
    C["用户主动开启、按用户本地时间发送的每日邮件"]

    A -->|"被拒绝：侵扰性和噪声过高"| B
    B -->|"进一步细化：固定 UTC 会造成发送时间困惑"| C
```

这样既保留了承重的演化过程，也不会让已经失效的旧文字继续与当前设计竞争。

## Brainstorming 不进入 spec 或 plan 也可以使用

BIC 不要求 Brainstorming 最终产出 design spec、implementation plan 或代码修改。

一次讨论完全可以始终停留在 Brainstorming 中。只要重要含义继续发生变化，它的 continuity
record 就可以继续更新；未来的新任务也可以通过精确 pointer 恢复它，或者直接把它作为当前
意图的可读权威。

当某个具体 revision 成为需要持久引用的 spec 或 handoff 输入时，使用 `save-version`
保存正文原文及必要主题/历史依赖；相同已保存版直接复用。这不增加语义 revision，也不结束
轮次。同一上下文中的持续阅读不产生新副本；`end` 更新自动保存新的已确认版本。

handoff 包含项目、稳定 ID、revision 和实际返回路径，并说明请求的是当前有效内容还是
某个已保存原版。以下是成功保存后的示例：

```text
BIC saved pointer: <project> | BIC-0001 rev 3
current: <project>/.brainstorming-intent/versions/BIC-0001/r3/current.md
history: <project>/.brainstorming-intent/versions/BIC-0001/r3/history.md
```

使用成功 apply/保存返回的路径，不能猜测路径，也不能用新交接摘要替代原文。保存版本保留
当时依据，不覆盖后来的用户权威，也不会自动更新或重新批准旧 spec。

## 补充同一份原生设计

**让未参加讨论的人也能读懂。** 作者结合对话、项目事实和已约定的 BIC 原文，
把要求、取舍、限制和可观察结果写进设计正文。已否决的方向留在历史中。
只有结束事实发生变化时，原设计仍然有效。实质要求变化时，修复并验证受影响部分。

**项目设计独立检查（builder check）。** 只给新读者设计正文和原生检查说明。
不附 BIC 指针、讨论过程或已有答案，请读者不跟随来源链接，直接判断正文是否充分。
无法安排独立读者时，按原生要求自查并说明局限。

例如，“再次导入同一文件应为零变化”仍留下一个问题。同一文件内两行互相矛盾怎么办？
主控回查已确认的约定，在这份设计里补上答案。此例中行顺序不可靠，因此应整份拒绝并
报告两个行号。单纯补漏无需新增意图修订，也无需让用户重复回答。标明主控自行决定的小事，
只把确实影响结果的未决选择合并到原生的一轮提问中，随后提交设计供批准。

**交接与执行。** 接收者有权且需要查阅原始依据时，提供精确指针、阅读范围和适用订正。
遵守各次审阅及复审的材料限制。已有研究简报与协议保持原有权限。计划沿用同一份已批准设计。
共享要求写在计划头的 `Global Constraints`，具体值、例外和断言写进负责的任务。
只写在阶段引言或 `Review Focus` 中不足以分配任务。主控在终审前执行收尾检查，
用可观察行为核对已接受的条件。修复实际缺项，升级本身不会使已有计划失效。

缓存简报和执行账本不能替代原文或转移写入权。切换工作树时，仍须对应原项目、记录 ID 和修订号。

约定输入不可用时，指出准确缺失的项目、记录、revision 或文件，从其显式原始来源或已知准确
副本恢复。上下文中已有的完整准确版本可以满足输入要求；新版、摘要或重建不能冒充原版。
不猜测其他关联，也不在没有新线索时重复已穷尽的搜索；读取旧内容时携带已登记的后续订正。
若无法恢复且本次事件尚无决定，说明缺项和影响的不确定性。允许提问时，请用户一次决定是否
接受缺少该输入继续。禁止提问时，说明受影响工作仍未解决。继续推进独立工作，不宣称已完成约定的
补充使用。用户接受缺项只覆盖本次事件；不能因为可见对话看似充分就判定未读资料可以跳过。

## 验证已发布的 revision

`apply` 成功后，使用它返回的 record ID 和 revision 检查实际落盘结果：

```text
validate --project PROJECT --record-id ID --current-only --expected-revision N
```

ID 和 expected revision 均为必填。若当前 revision 已推进，命令拒绝替换成新版进行验证。
检查覆盖当前正文、已登记的 part 与订正，以及存在时同一 revision 的保存副本；不读取无关
旧保存版本或其他记录的正文。manifest 元数据仍接受共享完整性检查。回执明确标注
`validation_scope: current`，不宣称整个 registry 已通过。

`validate --project PROJECT [--record-id ID]` 保留包含保存版本的完整性审计；
`commit-snapshot` 仍验证完整登记快照。无关历史材料的失败按其实际范围报告，不能单凭
该失败否定另行验证通过的当前结果。

## 读取、保存与关联输入

从运行时提供的 Skill 路径解析 `BIC_SKILL_DIR`，不要假设目标项目含有插件源码。把示例的
项目、record、revision、session 替换为准确已知值。以下示例假设项目已经使用 schema 2，
且 `BIC-0001` 当前为 revision 3：

```bash
BIC_SKILL_MD="/absolute/path/supplied-by-the-runtime/SKILL.md"
BIC_SKILL_DIR="$(cd "$(dirname "$BIC_SKILL_MD")" && pwd -P)"
BIC_PROJECT="/absolute/path/to/your-project"
python3 "${BIC_SKILL_DIR}/scripts/bic.py" read --project "$BIC_PROJECT" --record-id BIC-0001 --current
python3 "${BIC_SKILL_DIR}/scripts/bic.py" save-version --project "$BIC_PROJECT" --record-id BIC-0001 --revision 3
python3 "${BIC_SKILL_DIR}/scripts/bic.py" read --project "$BIC_PROJECT" --record-id BIC-0001 --revision 3
python3 "${BIC_SKILL_DIR}/scripts/bic.py" bind --project "$BIC_PROJECT" --session-id SESSION --record-id BIC-0001 --expected-revision 3
python3 "${BIC_SKILL_DIR}/scripts/bic.py" bind --project "$BIC_PROJECT" --session-id SESSION --lookup
```

`read --current` 返回实际有效版。`read --revision N` 优先读取保存版；若没有保存但恰好是
当前版，则返回 `source_kind: current`，其可变路径不能作为持久引用。不可用的旧版返回
`version_unavailable`，不会替换为较新版。

设置 binding 会保存预期的**当前 revision**，把准确保存路径登记在项目内的
`.brainstorming-intent/session-bindings.json`。若当前版已推进，使用旧 expected revision
设置绑定会返回 `revision_conflict`。已有 binding lookup 和 `read --revision N` 仍能
读取已保存旧版。lookup 只读，不会 armed，也不授予语义写入归属。

少见的长轮次可以按完整历史事件分卷，保留说明范围、条件和位置的稳定入口。先去重有效内容，
仍有需要时再按实际主题分组；current 保留全局约束及覆盖全部有效主题的导航。有效主题正文
仍是要求。字节数和 revision 数均不触发结束或换 ID。普通 read 返回有效主题与历史导航，
不展开全部存档。在任一 read 模式添加 `--event E1`，可读取有关旧事件及其已登记后续订正，
通过 original/view/source revision 区分时间。入口不足以判断相关性时扩展读取关联历史。
保留原事件，区分后来替代与 `recording_error`；离线旧文件不能证明不存在后续订正。

## 更新和冲突处理

每次成功更新都会增加 record revision。

复用最近成功操作已经确定的准确项目、record ID 和 revision。`status` 用于首次定位、
状态缺失或具体冲突，不在每次更新或显示回执前例行执行。expected-revision 检查及上述
写后定向验证保持不变。

writer 使用 expected-revision 检查。如果记录在读取后已经发生变化，本次更新会 fail
closed，controller 必须重新读取当前权威；它不会静默覆盖更新后的含义。

遇到不受支持的 schema 版本时，BIC 会进入只读的 compatibility hold，而不是静默迁移。

### 显式迁移 schema 1

BIC 0.2.3 和 0.3.0 均可读取和验证 schema 1。对于合法 schema 1，无论待提交标记为何值，
BIC `0.3.0` 的 `commit-snapshot` 都会返回 `migration_required`（退出码 2），
记录、Git 索引和 HEAD 保持不变。请先取得该项目的迁移授权，再使用前文的脚本和项目变量运行以下命令。

```bash
python3 "${BIC_SKILL_DIR}/scripts/bic.py" migrate --project "$BIC_PROJECT" --expected-schema 1
```

迁移保留 record ID、revision、current/history 原文字节和 pending 标志。结束状态记为
`unknown`，不推断完成，也不捏造未保存的历史版本。原内容进入 schema 2 工作结构，使用
返回的新路径。旧 schema 1 writer 遇到 schema 2 会只读 `compatibility_hold`，不能再让
旧 writer 更新已经迁移的项目。

旧 `bind --plugin-data ...` 调用返回 `binding_migration_required` 和项目内命令说明，
不会静默读取、移动或改写旧外部 binding 文件。重新关联需明确项目、session、record 和
预期当前 revision；不遍历或迁移其他项目。

## Git 行为

应用记录更新时不会自动调用 Git。

更新只会改变 `.brainstorming-intent/`，并报告 `commit_pending`。根据不同项目的规则，这些
持久化记录可能暂时作为项目自有的 working-tree changes 保留。

只有在已经获得明确 commit 授权后，才能使用 `commit-snapshot` 创建完整 registry
snapshot。该操作一起处理 manifest、全部活动记录、保存版 descriptor 及其依赖、订正正文，
同时保留无关 staged 或 modified 文件。非活动工作 slot、临时文件和 session runtime
state 不进入快照。若完整快照未获授权，成功记录的结果保持 `commit_pending`。

BIC 只报告 BIC 自己所管理路径的状态，绝不会据此声称整个 worktree 是干净的。

## 隐私与项目所有权

清理工作树前，检查其中是否有仅存于此的记录、保存版、会话绑定或仍需的草稿，包括被 Git 忽略的文件。
处置方式未明确时保留工作树。清理操作本身不授予搬移、提交或删除权限。
公开报告和审阅说明中不要包含私有路径、记录正文或会话标识。

BIC 会把选定的设计含义保存在使用它的项目中。这些记录可能包含该项目的信息，也可能根据
项目自身规则在之后被 commit 或 push。公开仓库之前，请检查这些记录。

可选 session recovery 在项目内写入 `.brainstorming-intent/session-bindings.json`。
它保存 session ID、项目/保存正文的绝对路径、record ID 和 revision，不保存设计正文或聊天
transcript。BIC 快照排除这个运行状态文件；绝对路径仍可能暴露用户名或项目名，其他分享
方式需要单独检查。

本仓库只包含产品源码、package metadata、公开文档、虚构示例和测试，不包含用户
transcript、项目记录、telemetry、hook 或网络服务。这里描述的是插件包本身，不代表 Codex
或用户环境中第三方工具的整体隐私行为。

## BIC 不会做什么

BIC 不会：

- 因为文本中出现 “brainstorming” 就自动激活；
- 修改或替代 Superpowers Brainstorming；
- 保存每条消息或维护完整聊天 transcript；
- 把每一个想法或措辞变化都当作持久决定；
- 让 helper script 自行判断用户的真实意图；
- 强制要求 spec、plan、task decomposition 或 implementation 阶段；
- 仅仅因为未来可能发生 compaction 或 handoff 就创建项目文件；
- 在没有明确授权时自动提交项目文件；
- 保证无需人工检查或修正就能捕获所有细节。

根 controller 仍然负责语义判断。只要记录的含义不完整或不准确，用户都可以检查并纠正
Markdown 权威。

## 兼容性

### BIC 0.3.0 与 Superpowers 7.1.0

BIC 0.3.0 保留 schema 2、既有命令和写入程序的版本约定。schema 2 项目无需迁移。
仅验证当前版时仍检查指定修订及其依赖，审计全部记录时使用完整验证。

104 项自动化检查全部通过，覆盖 schema 1 两种待提交状态下的快照拒绝、显式迁移和双语命令示例。
两次隔离的 Codex 任务都显式选择了项目内候选和 Superpowers 7.1.0。
一次报告两项技能均已启用，说明了独立检查的分工，没有创建记录。另一次使用了保存版决定
和仅写在历史中的限制，已结束的记录保持不变。另用独立读者模拟设计审阅和短任务。
在两任务案例中，两条原生简报命令均传递了共享限制及责任任务所需的断言。
这些观察只覆盖特定案例。升级后仍需在新任务中验证已发布插件及其实际加载。

### 历史版本

`0.2.3` 最终指令修订已通过 99 项机械测试（29 项 CLI、46 项 schema 2、9 项包检查和
15 项验证范围测试）。该数字只统计自动化检查。

此前针对 Superpowers `6.4.1` 的历史验证包括生命周期、原生执行案例，以及九个实际 Project
环境中的合成案例。较早候选的 probe 批准失败、最终指令修订的针对性复验及观察限制
均保留在 [0.2.3 说明](CHANGELOG.md#023---2026-09-23)中；并非所有较早案例都在最终
指令修订下重新执行。这些观察不证明普遍兼容性、普遍思考质量或净效率提升。

针对 Superpowers `6.4.2` 的增量源码审查未发现 BIC `0.2.3` 必须修改之处。该版
writing-plans 强调精确接口、具体值、测试断言和可检查的步骤，不再默认展开普通实现
正文；原生 self-review 与计划批准保持不变。一组有、无 BIC 的合成 plan-only 对照中，
两份计划都保留了已批准的具体条件、拒绝方向及其理由，本例未显示 BIC 的额外语义收益。
这一 plan-only 结果不证明实现正确、下游实际消费、普遍兼容性或净效率提升。

另一次对 BIC 组计划的本地 SDD 实际执行在最终实现中保留了共享测试条件，未改写已结束的 BIC 输入，
也未增加 BIC 审批门槛；独立 API 与 CLI 检查在各自接口上均通过了 11 个字面样例。
这些合成观察不证明生产或全部 Project 兼容、普遍质量收益，亦未逐字核实每个 worker
收到的全部输入。

历史兼容性方面，发布版 `0.1.4` 曾在 Linux 环境中使用 Superpowers `6.3.0` 与 Codex CLI
`0.149.1` 完成验证。确定性 writer 需要 Python `3.9+` 和 POSIX 文件锁。当前不支持原生
Windows；macOS 尚未经过实际验证。

发布说明请见 [CHANGELOG.md](CHANGELOG.md)，已发布版本请见
[GitHub Releases](https://github.com/GentleJinqi/Brainstorming-Intent-Continuity/releases)。

Superpowers 是独立依赖，不包含在本仓库内。Superpowers 或 Codex 后续发生变化时，在声明
支持前可能需要重新进行兼容性审核。

## 贡献和反馈

Bug、兼容性发现和功能建议请提交到
[GitHub Issues](https://github.com/GentleJinqi/Brainstorming-Intent-Continuity/issues)。

公开示例前，请移除项目名称、私有路径、prompt、凭据和其他敏感内容。

贡献方式见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

[MIT](LICENSE)
