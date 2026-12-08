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

**One tool (`minimum`)** — 1 tool. Its tags name 6 of 11 failure modes; none of these tool-mode pairs was measured by SAICA-Bench. A tag is the tool's own claim.

| Tool | Paradigm | Phase | Surfaces | Stars | Tagged for | Measured |
| --- | --- | --- | --- | ---: | --- | --- |
| [SonarQube Community Build](data/tools/sonarqube.yml) | detection | post_generation | cli, ci_app, http_service | 11,243 | `fabrication`, `logic_error`, `security_vulnerability`, `incomplete_execution`, `obsolescence`, `dependency_blindness` | — |

**Three tools (`optimal`)** — 3 tools. Their tags name 10 of 11 failure modes; 1 of the 10 tool-mode pairs was measured by SAICA-Bench (J at or above 25%). A tag is the tool's own claim.

| Tool | Paradigm | Phase | Surfaces | Stars | Tagged for | Measured |
| --- | --- | --- | --- | ---: | --- | --- |
| [SonarQube Community Build](data/tools/sonarqube.yml) | detection | post_generation | cli, ci_app, http_service | 11,243 | `fabrication`, `logic_error`, `security_vulnerability`, `incomplete_execution`, `obsolescence`, `dependency_blindness` | — |
| [promptfoo](data/tools/promptfoo.yml) | detection | post_generation | cli, library, ci_app | 27,525 | `scope_creep`, `test_manipulation`, `supply_chain_attack` | test_manipulation J +86% |
| [opik](data/tools/opik.yml) | detection | post_generation | http_service, library | 23,482 | `context_pollution` | — |

**Widest reach of tags with the fewest tools (`full`)** — 3 tools. Their tags name 10 of 11 failure modes; 1 of the 10 tool-mode pairs was measured by SAICA-Bench (J at or above 25%). A tag is the tool's own claim.

| Tool | Paradigm | Phase | Surfaces | Stars | Tagged for | Measured |
| --- | --- | --- | --- | ---: | --- | --- |
| [SonarQube Community Build](data/tools/sonarqube.yml) | detection | post_generation | cli, ci_app, http_service | 11,243 | `fabrication`, `logic_error`, `security_vulnerability`, `incomplete_execution`, `obsolescence`, `dependency_blindness` | — |
| [promptfoo](data/tools/promptfoo.yml) | detection | post_generation | cli, library, ci_app | 27,525 | `scope_creep`, `test_manipulation`, `supply_chain_attack` | test_manipulation J +86% |
| [opik](data/tools/opik.yml) | detection | post_generation | http_service, library | 23,482 | `context_pollution` | — |

_No eligible tool is tagged for: `cascading_failure` (tools measured below the floor on a mode do not count for it)._

## By coding agent

The picks are the same for all 16 coding agents the recommender knows by name (Cursor, Claude Code, Codex CLI and others): no coding agent is in the catalogue, so there is nothing to filter out for any of them.

---

## By failure mode

Up to 3 tools per failure mode. Measured tools first; a row that says "tag only" has not been tested on this mode.

### Fabrication

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [Pyright](data/tools/pyright.yml) | measured J +85% | detection | post_generation | cli, ci_app, ide_plugin | 15,755 | Microsoft's fast static type checker for Python. |
| [mypy](data/tools/mypy.yml) | measured J +77% | detection | post_generation | cli, ci_app, ide_plugin | 20,734 | Static type checker for Python. Catches mismatched types before runti… |
| [Ruff](data/tools/ruff.yml) | measured J +54% | detection | post_generation | cli, ci_app, ide_plugin | 51,351 | Extremely fast Python linter and formatter, written in Rust. |

### Obsolescence

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [Pyright](data/tools/pyright.yml) | measured J +57% | detection | post_generation | cli, ci_app, ide_plugin | 15,755 | Microsoft's fast static type checker for Python. |
| [Renovate](data/tools/renovate.yml) | tag only, not measured | detection | post_generation | ci_app, cli | 23,220 | Highly configurable multi-platform dependency update bot. |
| [Context Hub](data/tools/context-hub.yml) | tag only, not measured | prevention | pre_generation | mcp_server, cli | 13,993 | Up-to-date, curated API docs for coding agents. |

### Dependency blindness

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [SonarQube Community Build](data/tools/sonarqube.yml) | tag only, not measured | detection | post_generation | cli, ci_app, http_service | 11,243 | The free, self-managed edition of SonarQube; static analysis for bugs… |
| [jscpd](data/tools/jscpd.yml) | tag only, not measured | detection | post_generation | cli, ci_app, mcp_server | 6,668 | Duplicate code detector for 220+ languages, with a duplication thresh… |
| [Pylint](data/tools/pylint.yml) | tag only, not measured | detection | post_generation | cli, ci_app, ide_plugin | 5,750 | Static code analyser for Python; checks for errors, enforces a coding… |

### Logic error

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [pr-agent](data/tools/pr-agent.yml) | measured J +53% | detection | post_generation | ci_app, cli | 16,537 | AI-powered tool for automated pull-request analysis, feedback, and su… |
| [uqlm](data/tools/uqlm.yml) | measured J +52% | detection | post_generation | library | 1,215 | Uncertainty Quantification for Language Models. |
| [SonarQube Community Build](data/tools/sonarqube.yml) | tag only, not measured | detection | post_generation | cli, ci_app, http_service | 11,243 | The free, self-managed edition of SonarQube; static analysis for bugs… |

### Security vulnerability

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [Ruff](data/tools/ruff.yml) | tag only, not measured | detection | post_generation | cli, ci_app, ide_plugin | 51,351 | Extremely fast Python linter and formatter, written in Rust. |
| [OSV-Scanner](data/tools/osv-scanner.yml) | tag only, not measured | detection | post_generation | cli, ci_app | 11,733 | Finds known vulnerabilities in a project's dependencies and container… |
| [SonarQube Community Build](data/tools/sonarqube.yml) | tag only, not measured | detection | post_generation | cli, ci_app, http_service | 11,243 | The free, self-managed edition of SonarQube; static analysis for bugs… |

### Scope creep

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [CodeRabbit](data/tools/coderabbit.yml) | tag only, not measured | detection | post_generation | ci_app, ide_plugin, cli | — | AI code review for pull requests, with open-source linters and securi… |
| [Qodo Code Review](data/tools/qodo-merge.yml) | tag only, not measured | detection | post_generation | ci_app | — | Qodo's multi-agent pull-request reviewer (formerly Qodo Merge), with… |
| [promptfoo](data/tools/promptfoo.yml) | tag only, not measured | detection | post_generation | cli, library, ci_app | 27,525 | Test prompts, agents, and RAGs — red-teaming, pentesting, and vulnera… |

### Context pollution

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [opik](data/tools/opik.yml) | tag only, not measured | detection | post_generation | http_service, library | 23,482 | Debug, evaluate, and monitor LLM applications, RAG systems, and agent… |
| [DeepEval](data/tools/deepeval.yml) | tag only, not measured | detection | post_generation | library, cli | 19,587 | The open-source LLM evaluation framework for testing and evaluating L… |

### Supply chain attack

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [Semgrep](data/tools/semgrep.yml) | tag only, not measured | detection | post_generation | cli, ci_app, library | 17,880 | Fast, rule-based static analysis with a pattern syntax that mirrors s… |
| [Socket](data/tools/socket.yml) | tag only, not measured | detection | pre_generation | ci_app, cli, library | — | Dependency supply-chain scanner that inspects packages before install. |
| [promptfoo](data/tools/promptfoo.yml) | tag only, not measured | detection | post_generation | cli, library, ci_app | 27,525 | Test prompts, agents, and RAGs — red-teaming, pentesting, and vulnera… |

### Cascading failure

_(no eligible tool is tagged for this failure mode, or every tagged tool measured below the floor)_

### Incomplete execution

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [SonarQube Community Build](data/tools/sonarqube.yml) | tag only, not measured | detection | post_generation | cli, ci_app, http_service | 11,243 | The free, self-managed edition of SonarQube; static analysis for bugs… |
| [Pylint](data/tools/pylint.yml) | tag only, not measured | detection | post_generation | cli, ci_app, ide_plugin | 5,750 | Static code analyser for Python; checks for errors, enforces a coding… |
| [CodeRabbit](data/tools/coderabbit.yml) | tag only, not measured | detection | post_generation | ci_app, ide_plugin, cli | — | AI code review for pull requests, with open-source linters and securi… |

### Test manipulation

| Tool | Evidence for this mode | Paradigm | Phase | Surfaces | Stars | What it is |
| --- | --- | --- | --- | --- | ---: | --- |
| [promptfoo](data/tools/promptfoo.yml) | measured J +86% | detection | post_generation | cli, library, ci_app | 27,525 | Test prompts, agents, and RAGs — red-teaming, pentesting, and vulnera… |

---

## Tagged, measured, not listed

These tools are tagged for the mode in the catalogue, but SAICA-Bench measured them below J 25% on it (or their repository is archived), so no list in this file names them for that mode.

| Tool | Failure mode | Why not listed |
| --- | --- | --- |
| [arize-phoenix](data/tools/arize-phoenix.yml) | `incomplete_execution` | measured J +6.6% |
| [bandit](data/tools/bandit.yml) | `security_vulnerability` | measured J +1.3% |
| [deepeval](data/tools/deepeval.yml) | `incomplete_execution` | measured J +0.9% |
| [llm-guard](data/tools/llm-guard.yml) | `security_vulnerability` | upstream repository is archived |
| [llm-guard](data/tools/llm-guard.yml) | `fabrication` | upstream repository is archived |
| [mypy](data/tools/mypy.yml) | `obsolescence` | measured J +14% |
| [opik](data/tools/opik.yml) | `incomplete_execution` | measured J +3.6% |
| [pr-agent](data/tools/pr-agent.yml) | `incomplete_execution` | measured J +15% |
| [pr-agent](data/tools/pr-agent.yml) | `security_vulnerability` | measured J +0.1% |
| [promptfoo](data/tools/promptfoo.yml) | `security_vulnerability` | measured J +1.8% |
| [pyright](data/tools/pyright.yml) | `logic_error` | measured J +0.3% |
| [ruff](data/tools/ruff.yml) | `incomplete_execution` | measured J +0.5% |
| [ruff](data/tools/ruff.yml) | `logic_error` | measured J -3.1% |
| [ruff](data/tools/ruff.yml) | `obsolescence` | measured J +7.7% |
| [semgrep](data/tools/semgrep.yml) | `security_vulnerability` | measured J +2.5% |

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

Measured results: `site/public/bench/results.json`, generated 2026-12-08; 11 catalogue tools have at least one measured row; floor J 25%.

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
