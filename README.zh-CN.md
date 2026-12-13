# oh-my-dsh-lite

给 [DeepSeekRuntime](https://github.com/deepseek-ai)（DSH）用的精简预设：一份「先委派」的编排契约、
一个给子代理用的独立 worker 预设、以及一副较小的工具面。它是**纯预设数据** —— 一个
`cordis.patch.yml`，没有插件代码，也不锁宿主版本区间。

> English: [README.md](README.md)

## 两个预设

| 预设 id | 名册名 | order | 行数 | 谁在跑 |
| --- | --- | --- | --- | --- |
| `lite` | Lite | 20 | 15 | 你对话的那个会话 |
| `lite-sub` | Lite Sub | 90 | 12 | 它派出去的每个子代理 |

`lite` 是 `standard` 裁掉 plan mode、goal、调度器、Cordis 入口、文档工具与 `present`，
再加一段声明工作方式的人设前缀。`lite-sub` 给子代理：更小的工具面，外加一份报告契约。

## 契约说了什么

- **默认委派，更便宜就自己做**：可并行、吃上下文、边界机械、能独立验证的活交给子代理；
  一两次工具调用就能答的、或需要本会话活动状态的，自己做。
- **六个角色，写在简报第一行**：`explorer`（只读侦察）、`oracle`（判断与根因）、
  `reviewer`（验证门禁）、`designer`（UI/UX）、`fixer`（有界实现）、`librarian`（外部调研带 URL）。
- **并发**：独立任务放同一条消息，通常两到四个，各自范围不重叠。子代理不能再派活 ——
  需要拆解的简报由你自己规划。
- **验收**：子代理的报告是「带证据的主张」，不是事实。用它引用的锚点做最省的一次核实；
  两个子代理冲突时自己裁决后再对外说。
- **复核门禁**：以 commit / push / deploy 收尾的改动，落地前必须交给 reviewer ——
  diff 区间、真实复核命令与输出、以及你要声称的结论；要求明确 pass 或编号的阻塞缺陷。
  草稿文件与一次性探针免检。
- **节制**：小改动、复用既有模式，不向用户叙述委派机制。

## 从 `standard` 裁掉了什么

plan mode、goal、调度器、Cordis/开发入口、文档工具、`present`。文件工具、jobs、skills、
web、todo、压缩、子代理、ask-user、plugin-manager 全部沿用上游 `standard`。

## worker 预设

两个委派工具上都绑定了：

```yaml
- id: tool-subagent
  config:
    provider: spawn
    agentPreset: lite-sub
    allowedAgentPresets:
      - lite-sub
    maxDepth: 1
```

两个容易踩的点：

1. `agentPreset` 必须同时出现在 `allowedAgentPresets`，否则工具直接抛
   `tool-subagent: agentPreset must be included in allowedAgentPresets`。
2. `agentPreset` 只对 spawn 生效；`subagent_fork` 继承父预设，只能靠 `maxDepth` 约束。

为什么单独做一个预设，而不是在提示词里写「不许再派」？因为提示词只是礼貌，结构才是约束。
`lite-sub` 没有委派行、没有 `ask-user`、没有 plugin-manager、没有 workflow 引擎，
所以子代理无论简报怎么写都无法再派一层、无法等人回话、无法装代码。

子代理的人设是一份报告契约：每条结论要有锚点（路径+行号、真实命令与退出码、URL）；
禁止编造文件名/标识符/哈希；只动简报点名的文件；声称跑过就必须真跑；没验证的标「未验证」；
未被明确要求不得 commit / push / deploy / 装包。

## 前置

两个插件是**硬性前置**，不是可选项 —— patch 按名字引用它们，缺了不会优雅降级：

| 插件 | patch 需要它提供什么 | 缺了会怎样 |
| --- | --- | --- |
| `dsh-ops` | 两个预设里的 `ops-integration` 行（`ops_bash`/`ops_glob`/`ops_grep`/`ops_discover_tools`） | 行解析不到，预设挂不上 |
| `billion-context` | 两个预设行 `inject` 的 `biliBasicCompactionPolicy` 服务 | 行在等一个永不出现的服务，预设一直未挂载 |

```bash
dsh plugin --profile <name> add dsh-ops
dsh plugin --profile <name> add billion-context
```

想用官方 shell 工具代替 dsh-ops、或用原生压缩代替 billion-context，就得 fork 这份 patch 改两处：
`ops-integration` 行，以及 `preset-lite` / `preset-lite-sub` 上的 `inject`。

## 安装

先确认前置插件已在 profile 里。然后挂载本 bundle —— DSH 的 profile 挂 bundle 要两处：包能从
profile 的 `node_modules` 解析到，且名字列在 `dsh.profile.bundles`。纯 patch bundle 不需要在
`cordis.patch.yml` 里再多写一行。

```bash
# 1. 留一份 checkout；profile 指向它，之后的 git pull 就是更新
git clone https://github.com/Redstix/oh-my-dsh-lite.git ~/oh-my-dsh-lite

# 2. 链进 profile（Linux/macOS 用软链，Windows 用 junction）
ln -s ~/oh-my-dsh-lite ~/.dsh/profiles/default/node_modules/oh-my-dsh-lite
# Windows: cmd /c mklink /J "%USERPROFILE%\.dsh\profiles\default\node_modules\oh-my-dsh-lite" "%USERPROFILE%\oh-my-dsh-lite"
```

```jsonc
// 3. ~/.dsh/profiles/default/package.json
{
  "dependencies": { "oh-my-dsh-lite": "link:/home/you/oh-my-dsh-lite" },
  "dsh": { "profile": { "bundles": ["oh-my-dsh-lite"] } }
}
```

保留已有的 bundle，把新名字追加进去。指向 checkout 而不是复制文件是故意的：这样 `git pull`
就会更新 profile 实际运行的内容。如果你的 DSH 暴露了 `plugin_manager.install_bundle` 且接受
路径或 git URL，它会替你写好这两处。

**改完要重启 DSH** —— bundle patch 由 loader 在启动时组装，改它不会热重载。重启后名册里出现
`Lite` 与 `Lite Sub`。

想把 `lite` 设为新会话默认：

```yaml
- id: agent-preset-registry
  config:
    default: lite
    selectedDefault: lite
```

`selectedDefault` 是名册优先取用的字段，`default` 是兜底；已存在的会话保留它启动时的预设。

## 已知局限

- **角色是提示词标签，不是工具**：DSH 没有按角色的工具白名单，`explorer` 的只读是一句话，不是沙箱。
- **没有角色↔模型映射**：`modelSelection: true` 只表示可以手动给子代理选模型。
- **复核门禁是纪律不是门禁**：没有任何东西会拦住跳过它的提交。
- **绑定当前预设行结构**：按 0.3.0-rc 线 `@deepseek-ai/dsh-agent-preset` 的行结构写成，
  schema 一变就得改 YAML —— 反正这里全部面积就是 YAML。

## 来源

组合方式取自上游 `standard`；契约参考 [oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim)
（MIT）与 [oh-my-dsh-slim](https://github.com/ninipa/oh-my-dsh-slim)，但**不共享代码**，只共享想法 ——
预设本来就是干这个的。

## 许可

MIT，见 [LICENSE](LICENSE)。
