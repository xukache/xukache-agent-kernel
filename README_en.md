<h1 align="center">
  <img src="docs/assets/banner.svg" width="100%" alt="Agent Kernel">
</h1>

<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong></p>

<p align="center">
  <strong>Build an AI agent kernel from scratch in Python.</strong><br>
  Follow a single model call from the question you ask to a result your code can verify.
</p>

<p align="center">
  <a href="#run-your-first-test"><strong>Test</strong></a> ·
  <a href="#project-status">Status</a> ·
  <a href="docs/architecture.md">Design</a> ·
  <a href="DEV_SPEC.md#6-项目排期">Roadmap</a>
</p>

## Run your first test

**When you ask a model for 18 + 24, how does your code get the integer `42` back?** Run a local test to see how the adapter parses a JSON response and checks the type of the result.

You'll need [uv](https://docs.astral.sh/uv/) and Python 3.11. The first sync downloads dependencies. The test uses a simulated HTTP response, so you can run it without an API key.

```bash
git clone https://github.com/xukache/xukache-agent-kernel.git
cd xukache-agent-kernel
uv sync --locked
uv run pytest -q tests/integration/model -k converts_json_content
```

When you see `1 passed`, open the [test file](tests/integration/model/test_volcengine_adapter.py) and search for `converts_json_content`. Follow the data through three steps.

1. [Build the request](src/agent_kernel/model/schemas.py). `ModelRequest` carries the question `18 + 24` and a JSON Schema that requires an integer field named `result`.
2. [Parse the response](src/adapters/model/volcengine.py). The adapter decodes the response and validates it against the schema. Nearby tests cover incorrect fields and types.
3. [Check the result](tests/integration/model/test_volcengine_adapter.py). The test asserts both `response.structured_output == {"result": 42}` and `response.text is None`.

[RD-001](tests/real_dialogue/test_rd001_model.py) asks a live model the same question. It runs only when you explicitly enable it and may incur charges.

## Project status

| Branch | Where to start |
| --- | --- |
| [main](https://github.com/xukache/xukache-agent-kernel/tree/main) | The Model MVP is complete. Explore the [Model protocol](src/agent_kernel/model/protocols.py), the Volcengine adapter, structured output and streaming. |
| [architecture](https://github.com/xukache/xukache-agent-kernel/tree/architecture) | The Agent MVP is complete on this development branch. See the [agent loop](https://github.com/xukache/xukache-agent-kernel/blob/architecture/src/agent_kernel/agent/engine.py), the turn limit and [RD-002](https://github.com/xukache/xukache-agent-kernel/blob/architecture/tests/real_dialogue/test_rd002_agent.py). |

The kernel currently exposes a Python interface. There is no web service. Tool, Memory, Runtime and Workflow are still in design. Section 6 of the development spec tracks progress separately for [main](DEV_SPEC.md#6-项目排期) and [architecture](https://github.com/xukache/xukache-agent-kernel/blob/architecture/DEV_SPEC.md#6-项目排期).

## Reading guide

These questions map to the six core modules in the design. Check [project status](#project-status) to see which parts you can run. The design documents are in Chinese.

| Question | Start here |
| --- | --- |
| What changes when I switch model providers? | [Model protocol and adapters](docs/architecture/03-public-contracts.md) |
| Who decides to take another turn, and who runs the tool? | [Agent and Tool responsibilities](docs/architecture/01-module-boundaries.md) |
| How does an earlier conversation reach the next request? | [How Memory reads and writes data](docs/architecture/02-runtime-data-flow.md) |
| How do steps fit together, and who starts and stops a run? | [Workflow and Runtime](docs/architecture/00-overview.md) |

The [development spec](DEV_SPEC.md) organizes 47 tasks into eight learning stages. [Section 4](DEV_SPEC.md#4-测试与验收) explains what the local tests and live conversations verify. [Section 7](DEV_SPEC.md#7-从-agent-kernel-到完整-agent-系统) covers the path from the kernel to a business application.

## Model catalog

[config/models.yaml](config/models.yaml) defines the default model, endpoint and timeouts. Set `ANANHU_MODEL_CATALOG` to the path of another YAML file to switch catalogs. Put the name of the environment variable in `api_key_env` and keep the key itself in the environment.

<details>
<summary>Run local regression tests or enable live model tests</summary>

```bash
uv run pytest -q tests/unit tests/contract tests/architecture tests/integration
```

For a live test, configure the credentials listed in your model catalog, explicitly set `ANANHU_REAL_MODEL_SMOKE=1` and run `uv run pytest -q tests/real_dialogue/test_rd001_model.py`. With live testing disabled, the test records `NOT RUN`. Check the [test evidence](tests/support/real_dialogue_evidence.py) to confirm whether a real call took place.

</details>

## Documentation

- **Design** · [Architecture](docs/architecture.md) · [Public API contracts](docs/api-contracts.md) · [Backend conventions](docs/backend-conventions.md)
- **Decisions** · [Design records](docs/superpowers/specs/README.md) · [Spec versioning](docs/dev-spec/README.md) · [Spec changes](docs/dev-spec/versions/)
- **Maintenance** · [Architecture changes](docs/architecture/10-evolution-rules.md) · [Versioning](docs/architecture/README.md) · [Archived editions](docs/architecture/versions/) · [Changelog](docs/architecture/99-changelog.md)

<details>
<summary>How to use the documents and work on a task branch</summary>

### Documentation rules

`DEV_SPEC.md` tracks the development spec and task status. The architecture guides point to individual designs, and the decision records explain what was approved. Only plan implementation work for approved designs. Before changing a system boundary, create a complete new edition of the architecture. Published editions stay read-only.

### Task branches

Create a separate task branch from the latest `architecture`. Confirm the design, implement and verify the change, then wait for the user's approval of the result before updating task status, committing and merging. Documentation-only work leaves implementation progress unchanged. See [AGENTS.md](AGENTS.md) for the full process.

</details>
