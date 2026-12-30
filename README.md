# DSH PTC 创造模式

> **制作声明**：本项目的全部内容——预设配置、本地化文案、图标、文档、验证及 GitHub 发布——均由 DeepSeek Harness 的 AI 编程代理（由 `deepseek-flash` 模型驱动）在对话中全程设计、编写、测试并完成，无人工手写代码或人工代写文档。人类用户仅提出需求、确认安装/上传范围并选择 MIT 许可证。

面向 DeepSeek Harness 的独立 Agent 预设：为官方创造模式换上 PTC 工具面，让模型只用 `run_code` 编写程序来编排工具，完成插件、界面、技能与预设的定制。

## 特性

- **无原生工具残留**：模型实际收到的顶层工具 schema 只有 `run_code`；`read`、`write`、`skill`、`cordis_inspect`、`plugin_manager` 等只作为 `run_code` 内的 TypeScript SDK 绑定提供。
- **完整的创造能力**：保留官方创造模式（ID：`cordis`）的角色设定、`dsh-doc`、运行时检查、插件管理、插件市场、计划、上下文压缩、子 Agent 与工作流。
- **非破坏安装**：新增预设 ID `ptc-creator`，与官方创造模式并存，不覆盖任何内置预设。
- **零第三方依赖**：只使用 DSH 官方包；不依赖 `dsh-ops` 或其他社区插件。
- **轻量交付**：仅一个声明式配置包，无需构建步骤或运行进程。

## 工作原理

本预设的插件列表镜像 DSH 0.4.0-rc.1 官方创造模式（ID：`cordis`），唯一新增的条目是官方 PTC 根注册表：

```yaml
- id: tool-registry-ptc
  name: '@deepseek-ai/dsh-tool-registry-ptc'
```

因此模型直接看到的工具只有 `run_code`。其他能力仍由 DSH 官方工具插件提供，但只会成为程序内的 SDK 函数，不会作为顶层原生工具暴露。底层 `tool-fs`、`tool-cordis` 等条目的存在是 PTC 绑定所必需的，并不等于顶层保留了标准模式工具。

0.4.0-rc.1 的官方创造模式新增了 `progress-updates`，并移除了旧版的 workflow 编排（`@deepseek-ai/dsh-workflow-ptc`、`@deepseek-ai/dsh-tool-workflow` 已不在安装中）；本预设已同步这一结构，子 Agent 工具保留为顶层条目。

## 安装

要求：DSH `>=0.4.0-rc.1 <0.5.0`，且宿主已加载 PTC 运行时（默认 Web/Desktop 配置已加载）。

```powershell
git clone https://github.com/AlmostDeclaes/dsh-ptc-creator.git
```

在 DSH 的插件管理中从本地目录安装并启用这个文件夹，或者让已有 DSH 会话使用 `plugin_manager` 的 `install_bundle` 安装该目录的绝对路径。

## 使用

1. 新建会话，打开模式菜单并选择 **PTC 创造模式**；也可以在「Agent 预设」里查看它。
2. 直接描述你想为 DSH 增加的能力，例如：

   ```text
   检查当前已加载的预设和组合，并用 run_code 汇报结果。
   做一个把当前会话导出为 Markdown 的插件。
   ```

3. 模型会通过 `run_code({ code, description })` 调用 `tools.cordis_inspect`、`tools.plugin_manager`、`tools.read` 等 SDK 函数。

已有会话保留它启动时所选的组合；切换模式只对之后选择该预设的新会话生效。不同模式使用不同的系统提示词和工具 schema，不会共享请求的提示词缓存前缀。

## 已验证

在 DSH `0.4.0-rc.1`（Desktop，profile `desktop`）上验证过：

- 宿主 `agentPresets/list` 返回的 `ptc-creator` 没有 `broken` 诊断，预设成功挂载，模式菜单会收录它。
- 挂载后预设内的全部条目均处于可用状态（注册表审计无失败行）。
- 升级到 0.4.0-rc.1 后，此前的预设因引用已删除的 `dsh-workflow-ptc` / `dsh-tool-workflow` 而挂载失败，被界面从模式列表过滤掉，使用它的旧会话也无法恢复；本版本已修复该问题。
- 预设插件清单与同版本官方创造模式逐项对齐，仅新增 `tool-registry-ptc`。

较早版本（DSH `0.3.0-rc.1`）曾在真实会话中验证过：模型请求的 `tools` 只有 `run_code`，SDK 绑定与 `dsh-doc` 技能正常。

## 限制

- 依赖 DSH 的 PTC 运行时和上列官方包；后续 DSH 版本若调整预设声明或插件 ID，需要同步更新本仓库。
- `engines.dsh` 限制在 `>=0.4.0-rc.1 <0.5.0`；不匹配的 DSH 版本会被兼容性检查拦下。
- 本预设复制的是声明式插件清单，不会自动获得未来 DSH 升级给内置创造模式新增的能力。

## 卸载

在插件管理中禁用或卸载 **PTC 创造模式** 组合包即可移除该预设；也可以从 profile 清单移除对应依赖。删除仓库文件夹前请先卸载，因为本地安装以链接方式引用它。此操作不会修改官方创造模式或其他配置。

## 许可证

[MIT](LICENSE)
