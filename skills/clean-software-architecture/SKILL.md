---
name: clean-software-architecture
description: Enforce production-grade software engineering standards across all code generation, refactoring, and review tasks. Mandates modular separation of concerns, SOLID/DRY principles, strict input/output validation, resilience with zero-hardcoding and toggleable structured logging, separate unit and integration test files, surgical diff hygiene, high-level docstrings, and zero-secret open-source security.
---

# Clean Software Architecture & Production Hygiene

All generated or modified code—whether written by a human or an LLM—is production software and must adhere to these eight foundational engineering pillars.

## 1. Modularity & Separation of Concerns (SoC)

* **Decouple I/O from Business Logic:** Never mix network requests, database queries, CLI argument parsing, or filesystem reads/writes inside core calculation, transformation, or domain logic functions.
* **Single Responsibility per Module:** Keep modules cohesive and focused on one clear domain boundary. Split monolithic scripts into logical layers (e.g., `src/<package>/io/`, `src/<package>/core/`, `src/<package>/models/`, `src/<package>/cli/`).
* **Explicit Interfaces (Independent Yet Composable):** Modules must be independently testable without hidden global state, while composing cleanly through typed contracts (`dataclasses`, `TypedDict`, or `Pydantic` models) rather than untyped, deeply nested dictionaries.
* **Zero Test Code in Production Files:** Never place `pytest` test functions, mock fixtures, or ad-hoc `if __name__ == "__main__":` test harnesses inside production source modules (`src/`). Production code must never import from `tests/`.

## 2. SOLID & DRY Principles

* **Single Responsibility & Open/Closed:** Design functions and classes so each has one reason to change and can be extended via composition or interfaces without rewriting existing core logic.
* **Dependency Inversion:** Inject external clients, file paths, clocks, and configuration dependencies as parameters rather than hardcoding global singletons inside business logic.
* **Don't Repeat Yourself (DRY):** Extract duplicated validation, formatting, or transformation logic into well-named helper functions once a pattern appears more than twice—without over-abstracting premature edge cases.

## 3. Strict Input & Output Validation (Fail-Fast Contracts)

* **Validate All Function & Module Inputs:** Never assume incoming parameters, environment variables, API payloads, or CLI arguments are well-formed. Explicitly check types, non-empty values, numeric bounds, required keys, and allowed enums at the entry boundary, raising clear, descriptive exceptions (`ValueError`, `TypeError`, or custom domain errors) immediately.
* **Validate File & Artifact Ingestion:** Before processing an input file, verify that the path exists, is a regular file, is non-empty, and conforms to the expected schema/encoding/extension.
* **Validate Outputs Before Returning or Persisting:** Assert invariants on computed results before returning them to callers, and verify written output files (existence, non-zero byte size, valid schema/serialization) before reporting success.
* **Zero Silent NaNs or Corrupted State:** Explicitly guard against `None`, `NaN`, `inf`, empty collections, and divide-by-zero conditions so invalid state never propagates silently downstream.

## 4. Resilience, Zero-Hardcoding & Toggleable Observability

* **Zero Hardcoding & Centralized Configuration:** Never hardcode file paths, URLs, ports, thresholds, batch sizes, retry counts, timeouts, or magic numbers inside functions. All tunable parameters and environment-specific settings must live in typed configuration objects (`dataclasses` / `Pydantic`), config files, or environment variables with documented defaults.
* **No Bare `except:` or Silent Swallowing:** Never catch generic `Exception` without either re-raising with context (`raise DomainError(...) from exc`) or logging structured diagnostic details. Never silently ignore failures with `pass`.
* **Mandatory Timeouts & Bounded Retries:** Every external network call, subprocess, or lock acquisition must define an explicit, configurable timeout and bounded retry/backoff policy so a hung dependency cannot stall the application indefinitely.
* **Toggleable Structured Logging & Execution Tracing:** Never use raw `print()` statements for operational tracking in library or production modules. Use standard structured logging (`logger = logging.getLogger(__name__)`) with severity levels (`DEBUG`, `INFO`, `WARNING`, `ERROR`) that can be turned on, off, or adjusted at runtime via CLI flags (e.g., `--verbose` / `--quiet` / `--log-level`) or environment variables (`LOG_LEVEL`). Log major execution milestones, stage transitions, and external commands invoked (with secrets redacted) so operators always know where the program is in its lifecycle.

## 5. Surgical Diff Hygiene

* **Minimal Deltas Only:** When modifying existing files, change only the exact lines required to implement the fix or feature. Never rewrite an entire file when a targeted edit suffices.
* **Preserve `git blame` & Binary Deltas:** Do not reformat untouched lines, reorder unrelated imports, or alter whitespace/quotes outside the modified scope. Clean, minimal diffs protect `git blame` history and minimize over-the-air (OTA) binary patch sizes.
* **Respect Existing Conventions:** Match the repository's existing naming style, type-annotation conventions, and architectural patterns unless explicitly asked to refactor.

## 6. High-Level Documentation & Type Clarity

* **Purpose-Driven Docstrings:** Every public module, class, and function must include a concise docstring explaining **what** it does, its **inputs/outputs** (including raised validation exceptions), and **why** any non-obvious design decision exists.
* **Explicit Type Annotations:** Annotate all function signatures (parameters and return types) using standard typing syntax so contracts are self-documenting and statically verifiable.
* **No Line-by-Line Noise:** Avoid redundant inline comments that merely restate obvious syntax; reserve inline comments for complex invariants, edge cases, or domain rules.

## 7. Strictly Separated Unit & Integration Tests (`pytest`)

* **Dedicated Test Files Only:** Every test suite must live in its own dedicated file—never appended to a production module.
  * **Unit Tests (`tests/unit/test_<module>.py`):** Test a single module or function in complete isolation with all external I/O, network calls, clocks, and databases mocked or injected via `tmp_path`. Must run offline in milliseconds.
  * **Integration Tests (`tests/integration/test_<workflow>.py`):** Test real end-to-end interactions across module boundaries, filesystem pipelines, or external services in separate files so slow/external suites can be run independently (`pytest tests/unit` vs. `pytest tests/integration`).
* **One-Way Dependency Direction:** Test files import and exercise production modules; production modules remain 100% independent of test files.
* **Cover Boundaries & Validation Failures:** Every test file must cover the happy path, boundary conditions (empty inputs, `None`, min/max limits), and explicitly assert (`pytest.raises`) that invalid inputs or corrupted outputs raise the expected validation exceptions.

## 8. Zero-Secret Open-Source Security

* **Environment-Only Credentials:** Never hardcode API keys, tokens, passwords, private URLs, or internal hostnames in source code, tests, or default arguments. Load all secrets exclusively via environment variables (`os.environ` / `.env` excluded by `.gitignore`) and document required variable names in `.env.example`.
* **Sanitized Logging & Error Messages:** Never print, log, or include raw secrets, tokens, or sensitive payloads in exception strings or stack traces.
* **Safe Serialization & Subprocess Execution:** Never use `eval()`, `exec()`, `pickle.loads()` on untrusted data, or `subprocess(..., shell=True)`. Prefer safe formats (`json`, `safetensors`, `yaml.safe_load`) and parameterized argument lists.

## Pre-Completion Checklist

Before finalizing any code response or pull request, verify:

1. Are production source files, unit test files (`tests/unit/`), and integration test files (`tests/integration/`) strictly separated into distinct files?
2. Are business logic and I/O cleanly decoupled with one-way dependencies?
3. Are all function/file **inputs** validated at entry and **outputs** verified before return/write?
4. Are zero values hardcoded—with all paths, thresholds, and timeouts externalized into typed configuration?
5. Do external calls define explicit timeouts and specific exception handling (no bare `except:` or silent swallowing)?
6. Is structured, runtime-toggleable logging (`logging` levels via CLI/env) used to trace execution stages and external commands instead of `print()`?
7. Is the diff strictly minimal with zero unrelated formatting churn?
8. Do all public functions have type hints and clear docstrings?
9. Do companion `pytest` files cover happy paths, boundary edge cases, and `pytest.raises` validation failures?
10. Are zero secrets, tokens, or unsafe deserializers present anywhere in the code?
