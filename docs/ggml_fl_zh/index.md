# ggml-fl 文档中心

::::{admonition} 使用 AI 编程助手阅读 ggml-fl 文档
:class: tip flagos-llms-tip flagos-banner-zh

本文档提供 [`llms.txt`](https://llmstxt.org/) 文件，方便 AI 工具读取。可将下面的地址添加到 Cursor、Claude、Copilot，或其他支持文档 URL 的工具中：

```{raw} html
<div class="flagos-llms-banner">
  <code class="flagos-llms-url"></code>
  <button class="flagos-copy-btn" type="button">复制链接</button>
</div>
```
::::

**[入门指南](getting-started.md)**

- [发布说明](release-notes.md) — 后端、各厂商及其验收结果的版本记录。
- [概览](overview.md) — ggml-fl 是针对未修改的 `llama.cpp` 构建的树外后端，构建在 FlagOS 统一的多芯片后端之上。
- [入门指南](getting-started.md) — 后端与厂商插件的环境要求、构建与安装步骤，以及首次推理。
- [用户指南](user-guide.md) — 把后端加载进原版 llama.cpp，配置运行参数、执行测试并测量性能。
- [参考资料](reference.md) — 实测报告与调研记录，附上游源文件链接。

## 从这里开始

::::{grid} 1 1 2 2
:gutter: 2
:class-container: flagos-home-grid flagos-home-grid-primary

:::{grid-item-card} 快速开始
:link: quick-start
:link-type: doc

先构建主机模拟器，验证设备发现和算子调度，再转到真机运行。
:::

:::{grid-item-card} 选择目标硬件
:link: supported-hardware
:link-type: doc

查看各厂商支持状态、已测模型和算子覆盖范围。
:::

::::

## 浏览文档

::::{grid} 1 2 2 3
:gutter: 2
:class-container: flagos-home-grid

:::{grid-item-card} 安装与配置
:link: install
:link-type: doc

准备工具链、构建厂商插件并配置运行时加载。
:::

:::{grid-item-card} 理解架构
:link: architecture
:link-type: doc

了解 ggml-fl、llama.cpp 与厂商插件如何协作。
:::

:::{grid-item-card} 测试与性能
:link: testing
:link-type: doc

运行验收检查并了解已发布的性能数据。
:::

::::

```{toctree}
:caption: 入门
:maxdepth: 1
:hidden:

getting-started
quick-start
overview
requirements
install
```

```{toctree}
:caption: 用户指南
:maxdepth: 1
:hidden:

user-guide
features
runtime-configuration
supported-hardware
architecture
directory-layout
testing
performance
```

```{toctree}
:caption: 参考资料
:maxdepth: 1
:hidden:

reference
release-notes
release-notes-v010
```
