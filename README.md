<h1 align="center">
  <img src="docs/assets/banner.svg" width="100%" alt="Agent Kernel">
</h1>

<p align="center"><strong>简体中文</strong> · <a href="README_en.md">English</a></p>

<p align="center">
  <strong>用 Python 从零写一个 Agent 内核。</strong><br>
  从一次模型调用开始，跟踪提问怎样变成可验证的结果。
</p>

<p align="center">
  <a href="#跑通第一条测试"><strong>跑测试</strong></a> ·
  <a href="#当前状态">进度</a> ·
  <a href="docs/architecture.md">架构</a> ·
  <a href="DEV_SPEC.md#6-项目排期">学习路线</a>
</p>

## 跑通第一条测试

**问模型 18 + 24，程序怎样拿到整数 `42`？** 跑一次本地测试，看看适配器怎样解析返回的 JSON 文本，并按指定的类型检查结果。

准备好 [uv](https://docs.astral.sh/uv/)，项目使用 Python 3.11。首次同步需要下载依赖。下面的测试使用预设的 HTTP 响应，无需 API Key。

```bash
git clone https://github.com/xukache/xukache-agent-kernel.git
cd xukache-agent-kernel
uv sync --locked
uv run pytest -q tests/integration/model -k converts_json_content
```

看到 `1 passed` 后，打开[测试文件](tests/integration/model/test_volcengine_adapter.py)，搜索 `converts_json_content`。从这个函数可以看到三个步骤。

1. [构造请求](src/agent_kernel/model/schemas.py) · `ModelRequest` 带上问题 `18 + 24` 和一份 JSON Schema，要求 `result` 是整数。
2. [转换响应](src/adapters/model/volcengine.py) · 适配器解析响应，检查结果是否满足 Schema。如果返回了错误的字段或类型，测试也覆盖了相应的失败路径。
3. [检查结果](tests/integration/model/test_volcengine_adapter.py) · 断言 `response.structured_output == {"result": 42}`，同时检查 `response.text is None`。

想看同一个问题如何交给真实模型处理，可以读 [RD-001 真实对话用例](tests/real_dialogue/test_rd001_model.py)。它在本地测试之外单独启用，可能产生调用费用。

## 当前状态

| 分支 | 可以从哪里开始 |
| --- | --- |
| [main](https://github.com/xukache/xukache-agent-kernel/tree/main) | Model MVP 已完成。阅读 [Model 协议](src/agent_kernel/model/protocols.py)、火山引擎适配器、结构化输出和流式响应。 |
| [architecture](https://github.com/xukache/xukache-agent-kernel/tree/architecture) | 开发分支已完成 Agent MVP。查看[执行循环](https://github.com/xukache/xukache-agent-kernel/blob/architecture/src/agent_kernel/agent/engine.py)、轮次上限和 [RD-002](https://github.com/xukache/xukache-agent-kernel/blob/architecture/tests/real_dialogue/test_rd002_agent.py)。 |

当前通过 Python 调用，暂未提供 Web 服务。Tool、Memory、Runtime 和 Workflow 还在设计阶段。各分支的任务状态见对应的开发规格第 6 章（[main](DEV_SPEC.md#6-项目排期) · [architecture](https://github.com/xukache/xukache-agent-kernel/blob/architecture/DEV_SPEC.md#6-项目排期)）。

## 阅读顺序

六个核心模块各自回答一个问题。下面是设计分工，已实现范围见[分支进度](#当前状态)。

| 我想弄懂 | 从这里读 |
| --- | --- |
| 换一个模型服务，哪些代码要跟着改？ | [Model 的协议和适配器](docs/architecture/03-public-contracts.md) |
| 谁决定再问一轮，谁执行工具调用？ | [Agent 与 Tool 的职责](docs/architecture/01-module-boundaries.md) |
| 上一次对话的内容怎样进入下一次请求？ | [Memory 的读写路径](docs/architecture/02-runtime-data-flow.md) |
| 多个步骤怎样衔接，谁负责启动和停止？ | [Workflow 与 Runtime 的分工](docs/architecture/00-overview.md) |

[完整开发规格](DEV_SPEC.md) 按学习顺序组织了 8 个阶段、47 个任务。[第 4 章](DEV_SPEC.md#4-测试与验收) 说明本地测试和真实对话分别验证什么，[第 7 章](DEV_SPEC.md#7-从-agent-kernel-到完整-agent-系统) 讨论如何从内核扩展到业务应用。

## Model Catalog

默认模型、服务地址和超时在 [config/models.yaml](config/models.yaml) 中配置。要使用另一份目录，设置 `ANANHU_MODEL_CATALOG` 指向相应的 YAML 文件。`api_key_env` 只填写环境变量名，密钥留在运行环境里。

<details>
<summary>运行本地回归测试，或准备真实模型验收</summary>

```bash
uv run pytest -q tests/unit tests/contract tests/architecture tests/integration
```

真实对话用例需要先按模型目录配置凭证，再显式设置 `ANANHU_REAL_MODEL_SMOKE=1`，运行 `uv run pytest -q tests/real_dialogue/test_rd001_model.py`。未启用时，用例会记录 `NOT RUN`。检查[验收记录](tests/support/real_dialogue_evidence.py)才能区分真实调用与未运行的情况。

</details>

## 文档索引

- **理解设计** · [架构总览](docs/architecture.md) · [公共接口契约](docs/api-contracts.md) · [后端开发规范](docs/backend-conventions.md)
- **追踪决策** · [设计确认记录](docs/superpowers/specs/README.md) · [规格版本规则](docs/dev-spec/README.md) · [规格变更](docs/dev-spec/versions/)
- **维护边界** · [架构演进规则](docs/architecture/10-evolution-rules.md) · [架构版本](docs/architecture/README.md) · [历史正文](docs/architecture/versions/) · [维护记录](docs/architecture/99-changelog.md)

<details>
<summary>文档使用规则与任务分支流程</summary>

### 文档使用规则

`DEV_SPEC.md` 维护开发规格和任务状态，架构分册负责导航，设计记录保留确认依据。实施计划只拆解已确认的设计。变更系统边界前先创建新的完整架构版本，已发布的历史正文保持只读。

### 任务分支流程

从最新 `architecture` 创建独立任务分支。先确认设计，完成实现和验证，待用户确认结果后再更新对应的任务状态、提交并合并。纯文档任务保留当前进度。具体约定见 [AGENTS.md](AGENTS.md)。

</details>
