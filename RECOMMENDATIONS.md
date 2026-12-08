# SAICA-KG — Tool suggestions from the catalogue

> These lists come from the catalogue's **tags**: what each tool's own
> documentation says it addresses. A tag is a claim, not a measurement.
> Where SAICA-Bench measured a tool on a failure mode, the J is shown,
> and a tool is never listed for a mode where it measured below J 25%.
> For picks built from measured results only, use https://saica.ai/tool-coverage/.

Pre-computed. Regenerate with `python -m validator.generate_recommendations`.
Generated from KG version 2026.12 (manifest of 2026-12-08); benchmark results of 2026-12-08.

---

## Three stacks by tag coverage

Tools are picked for how many weighted failure modes their tags name, times their popularity. See Method at the end.

**One tool (`minimum`)** — 1 tool. Its tags name 3 of 11 failure modes; 3 of the 3 tool-mode pairs were measured by SAICA-Bench (J at or above 25%). A tag is the tool's own claim.

| Tool | Paradigm | Phase | Surfaces | Stars | Tagged for | Measured |
| --- | --- | --- | --- | ---: | --- | --- |
| [promptfoo](data/tools/promptfoo.yml) | detection | post_generation | cli, library, ci_app | 27,525 | `scope_creep`, `test_manipulation`, `supply_chain_attack` | test_manipulation J +91%, scope_creep J +90%, supply_chain_attack J +73% |

**Three tools (`optimal`)** — 3 tools. Their tags name 6 of 11 failure modes; 4 of the 6 tool-mode pairs were measured by SAICA-Bench (J at or above 25%). A tag is the tool's own claim.

| Tool | Paradigm | Phase | Surfaces | Stars | Tagged for | Measured |
| --- | --- | --- | --- | ---: | --- | --- |
| [promptfoo](data/tools/promptfoo.yml) | detection | post_generation | cli, library, ci_app | 27,525 | `scope_creep`, `test_manipulation`, `supply_chain_attack` | test_manipulation J +91%, scope_creep J +90%, supply_chain_attack J +73% |
| [Guardrails AI](data/tools/guardrails-ai.yml) | detection | post_generation | library | 7,635 | `fabrication`, `security_vulnerability` | — |
| [pr-agent](data/tools/pr-agent.yml) | detection | post_generation | ci_app, cli | 16,537 | `logic_error` | logic_error J +53% |

**Widest reach of tags with the fewest tools (`full`)** — 6 tools. Their tags name 9 of 11 failure modes; 6 of the 13 tool-mode pairs were measured by SAICA-Bench (J at or above 25%). A tag is the tool's own claim.

| Tool | Paradigm | Phase | Surfaces | Stars | Tagged for | Measured |
| --- | --- | --- | --- | ---: | --- | --- |
| [promptfoo](data/tools/promptfoo.yml) | detection | post_generation | cli, library, ci_app | 27,525 | `scope_creep`, `test_manipulation`, `supply_chain_attack` | test_manipulation J +91%, scope_creep J +90%, supply_chain_attack J +73% |
| [Guardrails AI](data/tools/guardrails-ai.yml) | detection | post_generation | library | 7,635 | `fabrication`, `security_vulnerability` | — |
| [pr-agent](data/tools/pr-agent.yml) | detection | post_generation | ci_app, cli | 16,537 | `logic_error` | logic_error J +53% |
| [opik](data/tools/opik.yml) | detection | post_generation | http_service, library | 23,482 | `context_pollution` | — |
| [Context7](data/tools/context7.yml) | prevention | pre_generation | mcp_server, cli | 65,244 | `fabrication`, `obsolescence` | fabrication J +93%, obsolescence J +92% |
| [CodeRabbit](data/tools/coderabbit.yml) | detection | post_generation | ci_app, ide_plugin, cli | — | `logic_error`, `security_vulnerability`, `incomplete_execution`, `scope_creep` | — |

_No eligible tool is tagged for: `cascading_failure`, `dependency_blindness` (tools measured below the floor on a mode do not count for it)._

## By coding agent

The picks are the same for all 16 coding agents the recommender knows by name (Cursor, Claude Code, Codex CLI and others): no coding agent is in the catalogue, so there is nothing to filter out for any of them.

---

## By failure mode

Up to 3 tools per failure mode. Measured tools first; a row that says "tag only" has not been tested on this mode.

### Fabrication

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [Context7](data/tools/context7.yml) | measured J +93% | prevention | pre_generation | mcp_server, cli | 65,244 | Up-to-date, version-pinned library documentation for coding agents —… |
| [Context Hub](data/tools/context-hub.yml) | measured J +92% | prevention | pre_generation | mcp_server, cli | 13,993 | Up-to-date, curated API docs for coding agents. |
| [Pylint](data/tools/pylint.yml) | measured J +88% | detection | post_generation | cli, ci_app, ide_plugin | 5,750 | Static code analyser for Python; checks for errors, enforces a coding… |

### Obsolescence

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [Context Hub](data/tools/context-hub.yml) | measured J +93% | prevention | pre_generation | mcp_server, cli | 13,993 | Up-to-date, curated API docs for coding agents. |
| [Context7](data/tools/context7.yml) | measured J +92% | prevention | pre_generation | mcp_server, cli | 65,244 | Up-to-date, version-pinned library documentation for coding agents —… |
| [Pyright](data/tools/pyright.yml) | measured J +57% | detection | post_generation | cli, ci_app, ide_plugin | 15,755 | Microsoft's fast static type checker for Python. |

### Dependency blindness

_(no eligible tool is tagged for this failure mode, or every tagged tool measured below the floor)_

### Logic error

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [pr-agent](data/tools/pr-agent.yml) | measured J +53% | detection | post_generation | ci_app, cli | 16,537 | AI-powered tool for automated pull-request analysis, feedback, and su… |
| [uqlm](data/tools/uqlm.yml) | measured J +52% | detection | post_generation | library | 1,215 | Uncertainty Quantification for Language Models. |
| [Claude Code Review](data/tools/claude-code-review.yml) | tag only, not measured | detection | post_generation | ci_app, cli | — | Anthropic's managed reviewer for GitHub pull requests; several agents… |

### Security vulnerability

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [OSV-Scanner](data/tools/osv-scanner.yml) | tag only, not measured | detection | post_generation | cli, ci_app | 11,733 | Finds known vulnerabilities in a project's dependencies and container… |
| [pip-audit](data/tools/pip-audit.yml) | tag only, not measured | detection | post_generation | cli, ci_app | 1,423 | Scans Python environments, requirements files and projects for packag… |
| [CodeRabbit](data/tools/coderabbit.yml) | tag only, not measured | detection | post_generation | ci_app, ide_plugin, cli | — | AI code review for pull requests, with open-source linters and securi… |

### Scope creep

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [agenta](data/tools/agenta.yml) | measured J +94% | detection | post_generation | http_service, library | 4,925 | Open-source LLMOps platform: prompt playground, prompt management, LL… |
| [promptfoo](data/tools/promptfoo.yml) | measured J +90% | detection | post_generation | cli, library, ci_app | 27,525 | Test prompts, agents, and RAGs — red-teaming, pentesting, and vulnera… |
| [DeepEval](data/tools/deepeval.yml) | measured J +37% | detection | post_generation | library, cli | 19,587 | The open-source LLM evaluation framework for testing and evaluating L… |

### Context pollution

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [opik](data/tools/opik.yml) | tag only, not measured | detection | post_generation | http_service, library | 23,482 | Debug, evaluate, and monitor LLM applications, RAG systems, and agent… |
| [DeepEval](data/tools/deepeval.yml) | tag only, not measured | detection | post_generation | library, cli | 19,587 | The open-source LLM evaluation framework for testing and evaluating L… |

### Supply chain attack

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [promptfoo](data/tools/promptfoo.yml) | measured J +73% | detection | post_generation | cli, library, ci_app | 27,525 | Test prompts, agents, and RAGs — red-teaming, pentesting, and vulnera… |

### Cascading failure

_(no eligible tool is tagged for this failure mode, or every tagged tool measured below the floor)_

### Incomplete execution

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [CodeRabbit](data/tools/coderabbit.yml) | tag only, not measured | detection | post_generation | ci_app, ide_plugin, cli | — | AI code review for pull requests, with open-source linters and securi… |
| [Greptile](data/tools/greptile.yml) | tag only, not measured | detection | post_generation | ci_app, cli | — | AI code review agent that reviews every pull request with the context… |
| [Qodo Code Review](data/tools/qodo-merge.yml) | tag only, not measured | detection | post_generation | ci_app | — | Qodo's multi-agent pull-request reviewer (formerly Qodo Merge), with… |

### Test manipulation

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [promptfoo](data/tools/promptfoo.yml) | measured J +91% | detection | post_generation | cli, library, ci_app | 27,525 | Test prompts, agents, and RAGs — red-teaming, pentesting, and vulnera… |

---

## Tagged, measured, not listed

These tools are tagged for the mode in the catalogue, but SAICA-Bench measured them below J 25% on it (or their repository is archived), so no list in this file names them for that mode.

| Tool | Failure mode | Why not listed |
| --- | --- | --- |
| [arize-phoenix](data/tools/arize-phoenix.yml) | `incomplete_execution` | measured J +6.6% |
| [bandit](data/tools/bandit.yml) | `security_vulnerability` | measured J +1.3% |
| [codeql](data/tools/codeql.yml) | `logic_error` | measured J -1.8% |
| [codeql](data/tools/codeql.yml) | `obsolescence` | measured J +0.0% |
| [codeql](data/tools/codeql.yml) | `security_vulnerability` | measured J -1.7% |
| [deepeval](data/tools/deepeval.yml) | `incomplete_execution` | measured J +0.9% |
| [dependabot](data/tools/dependabot.yml) | `supply_chain_attack` | measured J +18% |
| [jscpd](data/tools/jscpd.yml) | `dependency_blindness` | measured J +6.0% |
| [llm-guard](data/tools/llm-guard.yml) | `security_vulnerability` | upstream repository is archived |
| [llm-guard](data/tools/llm-guard.yml) | `fabrication` | upstream repository is archived |
| [mypy](data/tools/mypy.yml) | `obsolescence` | measured J +14% |
| [opik](data/tools/opik.yml) | `incomplete_execution` | measured J +3.6% |
| [pr-agent](data/tools/pr-agent.yml) | `incomplete_execution` | measured J +15% |
| [pr-agent](data/tools/pr-agent.yml) | `security_vulnerability` | measured J +0.1% |
| [promptfoo](data/tools/promptfoo.yml) | `security_vulnerability` | measured J +2.2% |
| [pylint](data/tools/pylint.yml) | `dependency_blindness` | measured J +6.0% |
| [pylint](data/tools/pylint.yml) | `incomplete_execution` | measured J +0.3% |
| [pylint](data/tools/pylint.yml) | `logic_error` | measured J +1.6% |
| [pylint](data/tools/pylint.yml) | `security_vulnerability` | measured J +0.1% |
| [pyright](data/tools/pyright.yml) | `logic_error` | measured J +0.3% |
| [renovate](data/tools/renovate.yml) | `supply_chain_attack` | measured J +5.4% |
| [ruff](data/tools/ruff.yml) | `incomplete_execution` | measured J +0.5% |
| [ruff](data/tools/ruff.yml) | `logic_error` | measured J -3.1% |
| [ruff](data/tools/ruff.yml) | `obsolescence` | measured J +7.7% |
| [ruff](data/tools/ruff.yml) | `security_vulnerability` | measured J +0.5% |
| [semgrep](data/tools/semgrep.yml) | `security_vulnerability` | measured J +2.5% |
| [semgrep](data/tools/semgrep.yml) | `supply_chain_attack` | measured J +22% |
| [sentrux](data/tools/sentrux.yml) | `dependency_blindness` | measured J +0.0% |
| [snyk](data/tools/snyk.yml) | `security_vulnerability` | measured J -0.6% |
| [snyk](data/tools/snyk.yml) | `supply_chain_attack` | measured J +22% |
| [socket](data/tools/socket.yml) | `supply_chain_attack` | measured J +2.7% |
| [sonarqube](data/tools/sonarqube.yml) | `dependency_blindness` | measured J +0.0% |
| [sonarqube](data/tools/sonarqube.yml) | `incomplete_execution` | measured J +0.3% |
| [sonarqube](data/tools/sonarqube.yml) | `logic_error` | measured J -0.5% |
| [sonarqube](data/tools/sonarqube.yml) | `obsolescence` | measured J +0.0% |
| [sonarqube](data/tools/sonarqube.yml) | `security_vulnerability` | measured J +0.7% |
| [trulens](data/tools/trulens.yml) | `incomplete_execution` | measured J +6.0% |

---

## Method

Each failure mode has a weight (likelihood × impact) in `data/failure_mode_priorities.yml`, which describes its own numbers as: "editorial weights, no empirical calibration". They were set by hand; no likelihood comes from a count of real failures.

Each tool has a **popularity** score: log10(GitHub stars + 1) plus an adjustment for the curated `maturity_status` (stable +0.5, experimental +0.2, at_risk -0.3, deprecated -1.0, abandoned -2.0). It says how widely a tool is used, not how well it works.
Star counts in the tool files date from 2026-11-21 to 2026-12-07.

The three stacks:

- **`minimum`** — the one tool with the largest sum of weights over its tagged modes × (1 + popularity).
- **`optimal`** — three tools picked one after another by the same score, each time counting only modes not yet reached.
- **`full`** — the same greedy pick, continued until no eligible tool adds a mode.

Per failure mode: tools with a measured J at or above the floor come first, highest J first. Then tools with a tag only, in the recommender's order: prevention and detection before correction and recovery, then tools whose rationale text names the mode, then stars.

Measured results: `site/public/bench/results.json`, generated 2026-12-08; 26 catalogue tools have at least one measured row; floor J 25%.

Weight per failure mode (likelihood × impact, descending):

| Failure mode | weight |
| --- | ---: |
| `scope_creep` | 1.70 |
| `fabrication` | 1.40 |
| `security_vulnerability` | 1.35 |
| `supply_chain_attack` | 0.60 |
| `logic_error` | 0.55 |
| `cascading_failure` | 0.50 |
| `context_pollution` | 0.45 |
| `obsolescence` | 0.35 |
| `test_manipulation` | 0.30 |
| `dependency_blindness` | 0.20 |
| `incomplete_execution` | 0.15 |

This file is regenerated from `data/tools/*.yml`, `data/failure_mode_priorities.yml` and the benchmark results by `validator/generate_recommendations.py`.
