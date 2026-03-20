# Superpowers 项目学习记录

记录日期：2026-03-20

## 1. 项目定位

`ai-superpowers` 不是传统意义上的业务系统，也不是单纯的提示词仓库，而是一套给多种 coding agent 使用的开发工作流系统。它的目标不是直接提供某个业务功能，而是把 AI 辅助开发过程标准化、流程化、可复用化。

项目核心思想是：

- 用一组可组合的 `skills` 约束 agent 的行为
- 用平台接入层把这些 `skills` 注入不同 agent 环境
- 用测试体系验证 skill 触发、平台适配和关键交互链路
- 用文档体系沉淀 spec、plan 和实现演进

换句话说，这个项目实现的是“给 agent 的软件开发操作系统”。

## 2. 项目整体目标

项目要解决的问题不是“让 agent 更会写代码”，而是“让 agent 在复杂开发任务里不要乱来”。

它重点控制以下风险：

- 一上来就写代码，需求没搞清
- 没有设计，导致边界和范围失控
- 没有计划，导致执行粒度过粗
- 没有测试先行，代码质量不稳定
- 没有独立 review，问题在长会话中被掩盖
- 不同平台接入方式不同，skills 难以复用

因此，Superpowers 通过技能链把开发流程固定成一条主线：

1. 先判断应该用什么 skill
2. 先做 brainstorming，不能直接写代码
3. 设计确认后写 implementation plan
4. 实现时走 TDD
5. 用 subagent 或执行型 skill 分任务推进
6. 每个阶段都要求 review 和验证
7. 最后再做分支收尾与交付决策

## 3. 仓库结构理解

### 3.1 核心目录

- `skills/`：项目主体，每个 skill 都是一份带触发条件和执行规则的行为规范
- `hooks/`：Claude/Cursor 等平台的启动注入逻辑
- `.opencode/`：OpenCode 插件和安装说明
- `.codex/`：Codex 安装说明
- `commands/`：旧命令接口的兼容层
- `docs/`：平台说明、实现说明、设计和计划产物
- `tests/`：验证技能触发、集成行为和 brainstorming server
- `agents/`：子代理角色提示词

### 3.2 对目录职责的理解

这个项目的“运行逻辑”并不集中在某个 `src/` 目录，而是分散在三类载体里：

- Markdown 协议：`skills/*/SKILL.md`
- 平台适配代码：插件、hook、安装入口
- 测试脚本：验证这些协议和接入逻辑是否真正生效

因此，不能用传统业务项目那种“从 controller/service/model 开始看”的方式理解它，应该改成：

1. 先看总体 workflow
2. 再看关键 skills 如何串联
3. 再看平台如何加载 skills
4. 最后看少量运行时代码和测试

## 4. 总体实现架构

### 4.1 架构抽象

这个项目可以抽象成 4 层：

#### 第一层：工作流规则层

由 `skills/` 组成，每个 skill 定义：

- 何时触发
- 必须做什么
- 不允许做什么
- 需要怎样与用户协作
- 需要如何和其他 skill 串联

这是项目最核心的层。

#### 第二层：平台注入层

由 `.opencode/plugins/superpowers.js`、`hooks/session-start`、安装文档等组成。

这层负责：

- 让目标平台发现 skills
- 在会话开始时注入 `using-superpowers`
- 处理工具名差异
- 让不同平台使用同一套 skill 内容

#### 第三层：可选运行时工具层

主要是 brainstorming 的视觉辅助服务：

- `skills/brainstorming/scripts/server.cjs`
- `skills/brainstorming/scripts/helper.js`
- `frame-template.html`

这层用于增强 brainstorming 阶段的可视化沟通，不是所有 skill 都需要。

#### 第四层：验证层

由 `tests/` 下各类测试构成，验证：

- skill 是否正确触发
- 插件是否正确注入
- brainstorming server 是否按预期运行
- 集成流程是否能在真实环境里跑通

### 4.2 关键设计思想

项目不是把流程写成一个状态机程序，而是把状态机写进 skill 规范。

也就是说，流程不是靠代码 `if/else` 驱动的，而是靠 agent 在会话中遵守 skill 协议驱动的。这是项目与传统软件实现最大的不同。

## 5. 最关键的 3 个 skill

我认为整个系统最关键的 3 个 skill 是：

- `using-superpowers`
- `brainstorming`
- `subagent-driven-development`

它们分别控制：

- 是否进入正确流程
- 是否完成设计阶段
- 是否稳定完成执行阶段

### 5.1 using-superpowers

文件：`skills/using-superpowers/SKILL.md`

#### 作用

它是整个系统的入口规则。它的目标是强制 agent 在做任何事之前，先检查 skill 是否适用。

#### 核心机制

- 只要有很小概率适用 skill，就必须先调用
- skill 优先于默认系统行为
- 但用户显式要求仍然是最高优先级
- 连澄清问题前也要先判断 skill

#### 为什么它重要

如果没有这个 skill，其他 skill 即使写得再好，也可能不会被调用。  
所以它不是业务 skill，而是“门禁 skill”。

#### 我的理解

这个设计是在解决 agent 的一个根本问题：太容易直接行动。  
`using-superpowers` 通过强约束把“先看流程”变成默认行为。

### 5.2 brainstorming

文件：`skills/brainstorming/SKILL.md`

#### 作用

它负责把一个模糊想法逐步变成清晰设计，并且禁止在设计确认前直接实现。

#### 核心流程

1. 探索项目上下文
2. 必要时提供 visual companion
3. 一次只问一个问题
4. 提供 2-3 个方案并解释 trade-off
5. 分段展示设计并逐段确认
6. 写 spec 文档
7. 走 spec review loop
8. 要求用户 review
9. 再切换到 writing-plans

#### 关键约束

- 没有设计确认前，不允许实现
- 简单任务也不能跳过设计，只是设计可以短
- 设计不仅是对话结果，还必须沉淀成文档

#### 我的理解

这个 skill 其实是在解决“过早编码”和“错误范围扩张”问题。  
它让 agent 先像产品经理和架构师一样工作，再像工程师一样动手。

### 5.3 subagent-driven-development

文件：`skills/subagent-driven-development/SKILL.md`

#### 作用

它负责执行 implementation plan，但不是由当前 agent 一路做完，而是把任务拆给新的子代理。

#### 核心流程

1. 控制代理读取 plan
2. 提取任务全文和上下文
3. 为每个任务派发新的 implementer
4. implementer 完成后先过 spec reviewer
5. 再过 code quality reviewer
6. 全部通过后标记完成
7. 所有任务完成后做最终 review 和收尾

#### 为什么要这样设计

它在解决三个问题：

- 长会话上下文污染
- 实现与评审角色混淆
- 大任务直接执行导致的稳定性下降

#### 关键优点

- 每个任务上下文独立
- 评审链路独立于实现链路
- review 顺序固定：先验收“做对了没有”，再验收“做得好不好”
- implementer 卡住时有明确状态分类，不是无脑重试

#### 我的理解

这个 skill 是项目里最像“工程流水线”的部分。  
它把 AI 写代码从“单人长跑”改造成了“调度 + 执行 + 双审查”的流水线。

## 6. 为什么 writing-plans 很关键

虽然上面我重点分析了 3 个核心 skill，但从系统衔接角度看，`writing-plans` 其实是最关键的中间层。

文件：`skills/writing-plans/SKILL.md`

它连接：

- 前面的 spec
- 后面的 implementation

如果没有它，设计只停留在抽象层，而执行又容易变粗糙。

它要求计划具备这些特点：

- 精确文件路径
- 清晰文件职责
- 任务拆分到 2-5 分钟粒度
- 每一步都包含测试和验证命令
- 强调 TDD、YAGNI、DRY、频繁提交

我的理解是：  
`writing-plans` 把“设计意图”翻译成“可操作指令”，是设计和执行之间最重要的桥梁。

## 7. TDD 在这个体系里的地位

文件：`skills/test-driven-development/SKILL.md`

这个项目不是把 TDD 当成最佳实践建议，而是把它当成不可妥协的铁律。

关键原则：

- 没有先失败的测试，就不允许写生产代码
- 如果先写了实现代码，要删掉重来
- 必须经历 RED -> GREEN -> REFACTOR
- 不能把“事后补测试”当成等价替代

我的理解：

Superpowers 的作者认为，AI 的一个天然风险是“看起来会写，但你不知道它是不是刚好写对”。  
TDD 在这里的作用不是教条，而是把“证明代码有意义”变成强制动作。

## 8. 平台接入实现

### 8.1 OpenCode 插件

文件：`.opencode/plugins/superpowers.js`

这是仓库里最明确的插件实现代码。

主要职责：

- 注册 `skills/` 目录到 OpenCode 配置
- 读取 `using-superpowers`
- 去掉 frontmatter 后注入系统提示词
- 追加工具映射说明

我的理解：

OpenCode 侧的做法很直接，就是把 Superpowers 变成“开箱即用的原生 skill 包”。

### 8.2 Claude/Cursor hook 注入

文件：

- `hooks/hooks.json`
- `hooks/session-start`

这套实现负责在会话启动时把 `using-superpowers` 注入上下文。

`session-start` 做的事包括：

- 找到插件根目录
- 读取 `using-superpowers`
- 转义成 JSON 可嵌入格式
- 根据当前平台输出不同字段
- 提示旧版自定义 skills 目录迁移

我的理解：

这相当于在会话一开始先把“工作守则”塞进 agent 脑子里。  
后续 skill 能否稳定生效，很大程度取决于这一步。

### 8.3 Codex 安装方式

Codex 侧主要通过 symlink 把 `skills/` 暴露给 `~/.agents/skills/`。

这说明项目对 Codex 的接入思路偏“利用原生 skill discovery”，而不是写复杂插件。

## 9. Brainstorming 可视化服务实现

### 9.1 server.cjs 的职责

文件：`skills/brainstorming/scripts/server.cjs`

这是项目里最像传统程序的地方。

它完成以下工作：

- 启动本地 HTTP 服务
- 提供 WebSocket 通道
- 自己实现 WebSocket 握手和帧编解码
- 扫描 `SCREEN_DIR` 找最新 HTML 页面
- 为 fragment 套 frame 模板
- 注入浏览器端 helper 脚本
- 监听文件变化后通知客户端 reload
- 把用户交互事件写到 stdout 和 `.events`
- 空闲超时自动退出
- owner 进程退出时自动回收

### 9.2 helper.js 的职责

文件：`skills/brainstorming/scripts/helper.js`

浏览器端脚本负责：

- 建立 WebSocket 连接
- 断线重连
- 缓存待发送事件
- 捕获带 `data-choice` 的点击
- 更新选中状态
- 更新页面提示条
- 暴露 `window.brainstorm` 供 HTML 调用

### 9.3 我对这个设计的理解

这套实现非常符合项目的整体风格：

- 运行时依赖很少
- 文件驱动，便于 agent 理解
- 浏览器和终端之间交互简单直接
- 不追求复杂前端框架，而追求可靠、轻量和可维护

## 10. 测试体系理解

### 10.1 测试不只验证代码，也验证代理行为

这个项目的测试重点不是单元函数，而是“技能系统是否真的会按预期工作”。

### 10.2 主要测试类别

#### brainstorm server 测试

目录：`tests/brainstorm-server/`

主要覆盖：

- 服务启动
- `.server-info` 写入
- waiting page 返回
- helper 注入
- full HTML 与 fragment 包装逻辑
- WebSocket 协议行为
- 事件写入 `.events`
- 多客户端广播
- 文件监听 reload

#### Claude Code 测试

目录：`tests/claude-code/`

主要覆盖：

- skill 是否能被正确调用
- CLI 环境里工作流是否跑通
- 集成测试脚本是否符合预期

#### skill-triggering / explicit-skill-requests

这些测试更接近“prompt 层行为测试”，验证：

- 某类用户表达能否触发正确 skill
- 显式要求某个 skill 时系统是否响应正确

#### subagent-driven-dev 示例测试

通过小型示例项目验证 subagent-driven-development 的执行链路。

### 10.3 我的理解

传统项目常见问题是：文档写了一套流程，代码跑的是另一套。  
这个仓库的测试体系很重要，因为它试图把“prompt 协议本身”也纳入可验证范围。

## 11. commands 目录的意义

`commands/brainstorm.md`、`commands/write-plan.md`、`commands/execute-plan.md` 现在主要是兼容层。

它们都在提示用户：

- 这些旧命令即将废弃
- 应改用对应的 superpowers skill

我的理解：

这反映了项目的一次重要架构升级：

- 旧模型：用户用命令调用能力
- 新模型：平台原生发现 skill，按任务自动触发

这说明项目正在从“命令集”进化成“行为系统”。

## 12. docs 目录的意义

这个仓库里的 `docs/` 不只是补充说明，而是实现体系的一部分。

它至少承担三种职责：

- 平台使用文档
- 项目自身设计与计划文档
- 方法论沉淀和演进记录

例如：

- `docs/README.codex.md`
- `docs/README.opencode.md`
- `docs/superpowers/specs/`
- `docs/superpowers/plans/`

我的理解：

Superpowers 要求 agent 在项目里沉淀 spec 和 plan，而它自己也遵循同样的方法。  
这让仓库不仅是代码仓库，也是这套方法论的实例。

## 13. 我对整个项目的综合理解

### 13.1 这不是提示词合集

如果只把它理解成“很多 prompt 模板”，会低估它。

更准确的理解应该是：

- 它定义了一套 agent 开发操作规程
- 用 skills 封装各阶段规则
- 用平台适配层把规程注入会话
- 用少量工具代码补齐可视化和平台桥接
- 用测试验证规程真实生效

### 13.2 它最强的地方

我认为它最强的不是某一个单独 skill，而是“把整个开发生命周期串起来”：

- 会话开始：先强制检查 skill
- 开始做事：先设计
- 设计完成：再写计划
- 准备实现：先测试
- 执行任务：子代理拆分 + review
- 任务完成：验证 + 分支收尾

这个闭环非常完整。

### 13.3 它最有工程价值的地方

在实际 AI 编程里，最贵的不是“写代码速度慢”，而是：

- 方向做错
- 隐式假设没暴露
- 代码写了但不可信
- 长链路任务中间跑偏

Superpowers 的价值就在于把这些高成本风险前置处理掉。

### 13.4 它的实现风格

整体风格我总结为：

- 轻运行时
- 重协议
- 重流程
- 重文档沉淀
- 重质量门禁
- 重跨平台复用

## 14. 对后续继续学习的建议

如果我要继续深入这个项目，建议按下面顺序读：

1. `skills/using-superpowers/SKILL.md`
2. `skills/brainstorming/SKILL.md`
3. `skills/writing-plans/SKILL.md`
4. `skills/subagent-driven-development/SKILL.md`
5. `skills/test-driven-development/SKILL.md`
6. `.opencode/plugins/superpowers.js`
7. `hooks/session-start`
8. `skills/brainstorming/scripts/server.cjs`
9. `tests/brainstorm-server/server.test.js`

这个顺序能先理解方法论，再理解接入方式，最后理解运行时和测试。

## 15. 一句话总结

Superpowers 项目实现的不是一个业务产品，而是一套让 coding agent 更像成熟工程团队运作的开发工作流系统。  
它的核心不是复杂代码，而是把“设计、计划、执行、测试、评审、收尾”这条链路做成了可注入、可复用、可验证的 skill 体系。
