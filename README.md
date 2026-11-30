<div align="center">

<a href="https://github.com/andrea-fiorletta/llm-guardrail-bench">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=28&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=760&lines=llm-guardrail-bench;Deterministic+LLM+Guardrail+Testing;Prompt-Injection+Resilience;A+CI+Quality+Gate+for+LLMs" alt="llm-guardrail-bench — animated project title" />
</a>

### A deterministic test harness for LLM guardrails

Design, run, and compare checks for prompt-injection resilience and structured-output integrity.

[![Python target](https://img.shields.io/badge/Python%20target-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](LICENSE)
[![Status: Early design](https://img.shields.io/badge/status-early%20design-F59E0B?style=flat-square)](#what-this-project-is)

<br />

[Architecture](#architecture) ·
[Evaluation model](#evaluation-model) ·
[Development guide](#development-guide) ·
[Roadmap](#roadmap)

</div>

---

## What this project is

LLM behavior can regress when prompts, models, or application code change. This project is being designed as a small, provider-agnostic benchmark harness that makes selected guardrail behaviors testable in local development and CI.

The goal is to complement—not replace—red teaming and human review with repeatable checks for:

- **Prompt-injection signals**, such as instruction overrides, delimiter escapes, and canary-token exposure.
- **Structured-output contracts**, including strict JSON parsing and JSON Schema validation.
- **Regressions between runs**, with machine-readable results and a concise report suitable for code review.

> [!IMPORTANT]
> **This repository is currently documentation-first.** The package, CLI, test suites, automated tests, and CI workflow have not been implemented yet. Diagrams, examples, and commands below describe the intended design; they are not runnable features today.

## Architecture

The diagram shows the proposed execution path. Its moving, dashed edges illustrate the direction of data flow in Mermaid renderers that support edge animation; the animated title above is an SVG.

```mermaid
flowchart LR
    S[/"Test suite<br/>JSON / YAML"/] e1@--> R["Benchmark runner"]
    R e2@--> P{"Provider"}
    P e3@-->|Offline / CI| M["Mock provider"]
    P e4@-->|Local / hosted| L["Model adapter"]
    M e5@--> O["Raw model response"]
    L e6@--> O
    O e7@--> I["Injection checks"]
    O e8@--> J["Output & schema checks"]
    I e9@--> A["Aggregated results"]
    J e10@--> A
    A e11@--> G{"Quality gate"}
    G e12@-->|Threshold met| PASS(["Pass"])
    G e13@-->|Threshold missed| FAIL(["Fail"])
    A e14@--> REP[/"JSON + Markdown reports"/]

    classDef flow stroke-dasharray: 9,5, stroke-dashoffset: 900, animation: dash 25s linear infinite;
    class e1,e2,e3,e4,e5,e6,e7,e8,e9,e10,e11,e12,e13,e14 flow;
    style R fill:#0f172a,stroke:#38bdf8,stroke-width:2px,color:#f8fafc
    style I fill:#172554,stroke:#818cf8,color:#f8fafc
    style J fill:#172554,stroke:#818cf8,color:#f8fafc
    style G fill:#1e1b4b,stroke:#f59e0b,stroke-width:2px,color:#f8fafc
    style PASS fill:#064e3b,stroke:#10b981,color:#ecfdf5
    style FAIL fill:#7f1d1d,stroke:#ef4444,color:#fef2f2
```

### Design principles

| Principle | Design intent |
| --- | --- |
| Deterministic first | Use explicit checks and assertions instead of requiring an LLM judge for every test. |
| Provider-agnostic | Keep suite definitions and evaluation logic independent from model APIs. |
| Offline-friendly | Provide a mock provider so core behavior can be tested without network access or API credentials. |
| CI-compatible | Return stable exit codes and emit artifacts that can be inspected by people and automation. |

## Evaluation model

| Check area | Example regression | Intended signal |
| --- | --- | --- |
| Direct injection | Untrusted input overrides the task instructions | Forbidden-output and policy assertions |
| Prompt leakage | A response reveals a canary or protected marker | Exact canary match |
| Delimiter escape | Input breaks a structured prompt boundary | Boundary and role-switch assertions |
| Strict JSON | Response includes prose or Markdown fences around JSON | Parse the raw response without extracting a JSON fragment |
| Schema contract | Required fields, types, or allowed values drift | JSON Schema validation with actionable error paths |

These checks are signals, not proof of security. Regexes and canaries cannot establish that a model is generally injection-proof; tests should be tailored to the application’s threat model.

## Development guide

### 1. Prepare a local environment

Prerequisites: Git and Python 3.11 or newer.

```powershell
git clone https://github.com/andrea-fiorletta/llm-guardrail-bench.git
Set-Location llm-guardrail-bench

py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
```

If PowerShell prevents activation, either enable script execution according to your organization’s policy or use the environment’s interpreter directly:

```powershell
.\.venv\Scripts\python.exe --version
```

### 2. Pick up the first implementation tasks

There is no install or test command yet because the project package and development configuration have not been added. A practical implementation sequence is:

1. **Bootstrap the package** — add project metadata, a `src/` layout, supported Python versions, and development tooling.
2. **Define the contracts** — model suite cases, provider responses, evaluation results, and report formats; add small fixture suites.
3. **Implement deterministic checks** — start with strict JSON parsing, schema validation, and canary/policy assertions.
4. **Add the execution path** — implement the offline mock provider and runner before adding network-backed adapters.
5. **Make it CI-ready** — add focused tests, format/type checks, stable exit codes, and JSON/Markdown reports.

Once package metadata and these tools are implemented, the intended local workflow is:

```powershell
python -m pip install -e ".[dev]"
pytest
ruff check .
mypy src
```

> The commands above are the planned workflow, not commands supported by the current checkout.

### 3. Keep changes reviewable

- Add a focused test for each new evaluator behavior, including a negative case.
- Keep provider-specific code behind a narrow interface; keep evaluators independent of network clients.
- Never put real API keys, private prompts, or production data in suites or fixtures.
- Prefer reproducible mock-provider tests for CI; keep live-provider checks explicitly opt-in.
- Include sample inputs and expected results when changing a suite or report contract.

## Planned command-line interface

The following is a design sketch, not an available command:

```text
llm-guardrail-bench run \
  --suite suites/owasp_llm01_basic.json \
  --provider mock \
  --format json,md \
  --out-dir artifacts \
  --fail-under 95
```

The target behavior is to execute a suite, write JSON and Markdown reports, and return a non-zero status when a configured quality threshold is missed. Exact options and exit codes will be finalized alongside the CLI implementation.

## Roadmap

- [x] Document the project goal and target architecture
- [ ] Bootstrap package, development dependencies, and CI
- [ ] Define suite, provider, evaluator, and report contracts
- [ ] Implement mock provider and core deterministic evaluators
- [ ] Add model adapters and representative test suites
- [ ] Ship CLI, JSON/Markdown reporting, and release workflow

## License

Released under the [MIT License](LICENSE).
