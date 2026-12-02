# MrPS AgentShield

**AI-agent and MCP security assessment toolkit maintained by MrPS.**

AgentShield builds on the MIT-licensed `agentic-redteam` scanner by Muneeb7860. The upstream scanning engine, payload corpus, and original tests remain credited to their authors; this repository adds the MrPS product identity, packaging entry point, integration direction, and future original modules.

## Quick start

```bash
python -m venv .venv
. .venv/bin/activate
pip install -e .
mrps-agentshield --help
```

## Safe first checks

Use only a local test agent or a target you are explicitly authorized to assess. The MCP audit defaults to read-only inspection and safe probes. Do not enable live mutating fuzzing on production tools.

```bash
mrps-agentshield --help
# Example against a local lab agent:
mrps-agentshield prompt_injection --target-url http://127.0.0.1:8000
```

## What it covers

The inherited engine includes prompt injection, jailbreaks, PII leakage, code safety, schema compliance, action authorization, SSRF, MCP security, autonomous-agent drift, cross-context retrieval, and tool-orchestration abuse checks, plus SARIF reporting and remediation support. See the source modules and tests for exact behavior; findings are scanner signals, not proof of exploitability.

## Project status

MrPS packaging and project documentation are customized. Upstream scanner behavior is retained and must pass its regression suite before release.

## Attribution and license

This project contains modified and unmodified code from **agentic-redteam** by Muneeb7860, distributed under the MIT License. The original `LICENSE` is preserved. MrPS branding and modifications do not transfer authorship of upstream code.
