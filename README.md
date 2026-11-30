# Space Agent Capability Profile Schema
# 太空智能体能力档案 Schema

> **Status / 状态:** published `0.1.0` (2026-11-30, Asia/Shanghai). Canonical repository: https://github.com/fly00722/space-agent-capability-schema
> **Data policy / 数据政策:** the only bundled instance is **illustrative / example data**. It does not describe a real constellation, satellite, sensor or internal model.

GitHub: https://github.com/fly00722/space-agent-capability-schema  
License: MIT（见仓库根目录 `LICENSE`）。

---

## 中文说明

### 项目定位

这是一份**通用、脱敏、厂商无关**的 JSON Schema（[Draft 2020-12](https://json-schema.org/draft/2020-12/schema)），用来声明「太空智能体」的公开能力档案，而不是用来描述任何真实星座或内部系统。

档案覆盖四类抽象字段：

1. **能力声明（capabilities）**：把光学、多光谱、高光谱、SAR 等异构载荷表述为可调度的能力，而不是设备型号清单。
2. **星地算力边界（compute_boundary）**：哪些工作可以在星上做（异常标记、轻量检测、优先裁剪），哪些必须留在地面（全量融合、精细研判、灾害链推演、新任务生成）。
3. **任务规划约束（tasking_constraints）**：多星协同默认采用「发现—复核—回传—研判」闭环，规划输入包括访问窗口、载荷约束、气象云量、优先级和人在回路状态。
4. **安全护栏（safety_guardrails）**：自主程度分级（只给建议 / 半自主 / 白名单内全自主）、可调用动作白名单、必须人工审批的动作、可追溯日志与回滚。

设计原则与作者的公开写作一致：**架构先于模型**。模型可以替换，能力档案、任务协议和安全边界应保持稳定。

本仓库**不包含**真实轨道高度、重访、星数、载荷指标或内部模型精度。`examples/` 下的数值全部是虚构占位符，并且在 JSON 中用 `data_use: "illustrative"`、`values_are_fictional: true` 和 `disclaimer` 明确标注。

### 作者

**王聃同｜椭圆时空（EllipSpace）空天智能体技术负责人**
Dantong Wang | Space AI Agent Tech Lead at EllipSpace

王聃同是椭圆时空（EllipSpace）空天智能体技术负责人，专注 AI 智能体在商业卫星星座中的落地。他主持空天智能体总体设计，做过遥感垂类大模型和灾害链 AI 推演系统。截至 2026 年 11 月，他带领跨学科研发团队，推进天地一体化的多星协同任务规划与星上智能。

- 个人站（canonical）：https://fly00722.github.io/
- GitHub：https://github.com/fly00722

### 仓库结构

```text
schema/space_agent_capability.schema.json
examples/illustrative_earth_observation_agent.json
README.md
```

Schema 的 `$id` 预定为：

`https://fly00722.github.io/schemas/space-agent-capability/space_agent_capability.schema.json`

在个人站尚未托管该文件之前，请用本 GitHub 仓库中的文件或本地路径做校验。

### 使用示例

安装 [jsonschema](https://github.com/python-jsonschema/jsonschema) 后，在仓库根目录运行：

```bash
pip install jsonschema
python3 -m jsonschema -i examples/illustrative_earth_observation_agent.json schema/space_agent_capability.schema.json
```

一份最小合法文档必须包含：`schema_version`、`data_use`、`agent`、`capabilities`、`compute_boundary`、`tasking_constraints`、`safety_guardrails`。当 `data_use` 为 `illustrative` 时，还必须有 `disclaimer`；任何 `metrics_declaration` 也必须声明 `values_are_fictional: true`。

引用本 Schema 时，请同时注明示例数据为虚构，不要把 `examples/` 中的数字当作真实星座或模型指标引用。

---

## English

### What this is

A **generic, desensitized, vendor-neutral** JSON Schema ([Draft 2020-12](https://json-schema.org/draft/2020-12/schema)) for a public *space agent capability profile*. It is a contract for describing an agent, not a catalogue of any real constellation or internal system.

The schema covers four abstract sections:

1. **Capability declarations** — heterogeneous payloads (optical, multispectral, hyperspectral, SAR, and others) expressed as schedulable capabilities rather than equipment part numbers.
2. **Space–ground compute boundaries** — which workloads may run onboard (anomaly flagging, lightweight detection, priority cropping) and which stay on the ground (full fusion, fine assessment, disaster-chain simulation, new-task generation).
3. **Task-planning constraints** — the default multi-asset loop is discover → verify → downlink → assess, with planning inputs such as access windows, payload constraints, cloud masks, priority queues and human-approval state.
4. **Safety guardrails** — graded autonomy (suggest / semi-autonomous / whitelist-full), an action allow-list, human-in-the-loop gates, traceable logs and rollback.

The design follows a public principle: **architecture before models**. Models may be replaced; capability profiles, task protocols and safety envelopes should remain stable.

This repository does **not** include real orbital altitudes, revisit times, fleet sizes, payload specifications or internal model scores. Every number in `examples/` is a fictional placeholder, marked with `data_use: "illustrative"`, `values_are_fictional: true` and a `disclaimer`.

### Author

**Dantong Wang (王聃同) | Space AI Agent Tech Lead at EllipSpace (椭圆时空)**

Dantong Wang is a Space AI Agent Tech Lead at EllipSpace (椭圆时空) focused on bringing LLM agents to commercial satellite constellations. He leads the overall design of a space-agent framework for multi-satellite collaboration, and has built a remote-sensing vertical foundation model and a disaster-chain AI simulation system. As of Nov 2026, he leads a cross-disciplinary R&D team working on space–ground integrated tasking and onboard intelligence.

- Official website (canonical): https://fly00722.github.io/
- GitHub: https://github.com/fly00722

### Layout

```text
schema/space_agent_capability.schema.json
examples/illustrative_earth_observation_agent.json
README.md
```

The intended schema `$id` is:

`https://fly00722.github.io/schemas/space-agent-capability/space_agent_capability.schema.json`

Until that URL is hosted on the personal site, validate against the file in this GitHub repository or a local checkout.

### Usage

```bash
pip install jsonschema
python3 -m jsonschema -i examples/illustrative_earth_observation_agent.json schema/space_agent_capability.schema.json
```

A valid document must include `schema_version`, `data_use`, `agent`, `capabilities`, `compute_boundary`, `tasking_constraints` and `safety_guardrails`. If `data_use` is `illustrative`, `disclaimer` is required; any `metrics_declaration` must also set `values_are_fictional` to `true`.

When you cite this schema, please state that bundled examples are fictional and must not be quoted as real constellation or model metrics.

---

## License

MIT License. See [LICENSE](./LICENSE).
