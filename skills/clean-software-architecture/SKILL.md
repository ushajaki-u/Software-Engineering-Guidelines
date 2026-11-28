---
name: clean-software-architecture
description: Enforce production-grade software engineering standards across all code generation, refactoring, and review tasks, calibrated to a declared rigor level (POC vs. Production). An always-on core (zero-secret security, separation of concerns, surgical diffs, docstrings, a smoke test) applies to every task; a production tier adds strict input/output validation, resilience with zero-hardcoding and toggleable structured logging, separated unit/integration tests, and SOLID/DRY layering. Surfaces trade-offs to the human instead of silently over- or under-applying.
---

# Clean Software Architecture & Production Hygiene

All generated or modified code—human- or LLM-written—is software you must be able to trust. Apply these standards at a **calibrated rigor level**: never as blind ceremony, and never skipped entirely.

## Rigor Mode (decide first)

Every coding task runs in one of two modes. **The Always-On Core applies in both.** The Production Tier is added based on the mode.

* **POC / Quick (default):** Exploratory scripts, demos, one-off analysis, spikes. Apply the Always-On Core only — fast, but never sloppy on secrets or structure.
* **Production:** Code that is shared, long-lived, scheduled, user-facing, or safety-critical. Apply the Core **plus** the full Production Tier.
* **Choosing:** Default to POC/Quick. Escalate to Production when the human says "harden / productionize / ship," or when the code is shared or safety-critical. **If the mode is ambiguous, ask the human — do not guess.**
* **Announce the active mode** at the start of any coding task (e.g., "POC mode — core only"), so the human can override in one word.
* **Surface trade-offs, don't silently decide:** When a rule would add disproportionate effort, or a judgment call appears (hardcode vs. config, `dataclass` vs. `Pydantic`, skip vs. write a test), state the trade-off and ask — never silently over-engineer *or* silently cut the corner.

---

## Always-On Core (both modes — cheap, non-negotiable)

Inexpensive and never skipped, even for a throwaway POC.

* **Zero secrets.** Never hardcode API keys, tokens, passwords, or internal URLs/hostnames in source, tests, or default arguments. Load them only from environment variables (`os.environ` / a `.gitignore`d `.env`) and document the names in `.env.example`.
* **Safe execution.** Never `eval()`, `exec()`, `pickle.loads()` untrusted data, or `subprocess(..., shell=True)`. Prefer `json`, `yaml.safe_load`, `safetensors`, and parameterized argument lists.
* **Separate I/O from logic.** Do not mix network calls, DB queries, CLI parsing, or filesystem reads/writes inside core calculation/transformation functions. Pass parsed data in, return structured results out — this is what later makes testing cheap.
* **Intentional, toggleable output.** Use leveled output that can be turned up or down, not scattered debug noise. A `print()` gated behind a `--verbose` flag counts; the `logging` module is preferred because its level is runtime-controllable (see *Logging*).
* **A top docstring + type hints on public signatures.** One concise docstring (what / inputs-outputs / why) per module and public function, plus type annotations on public parameters and returns. Cheap and self-documenting.
* **One happy-path smoke test.** Even a POC ships with at least one test proving the main path runs and returns the expected shape — so "it works" is verified, not assumed.
* **Surgical diffs on existing files.** Change only the lines required; never reformat, reorder imports, or touch whitespace outside the edited scope (protects `git blame` and OTA binary deltas). Present a minimal unified diff, not a full-file rewrite, unless a rewrite is requested. Match the repo's existing conventions.
* **DRY when it repeats.** Extract a duplicated rule/helper into one authoritative function once the pattern appears a third time — without over-abstracting one-offs.

---

## Production Tier (adds on top of the Core)

Applied when the code is shared, long-lived, scheduled, user-facing, or safety-critical.

### Strict Input & Output Validation (fail-fast contracts)
* Validate all inputs at the entry boundary — types, non-empty, numeric bounds, required keys, allowed enums — raising clear exceptions (`ValueError`, `TypeError`, domain errors) immediately.
* Before ingesting a file, verify it exists, is a regular non-empty file, and matches the expected schema/encoding/extension.
* Assert invariants on outputs before returning or persisting; verify written files (exist, non-zero, valid schema) before reporting success.
* Guard against silent `None` / `NaN` / `inf` / empty-collection / divide-by-zero so invalid state never propagates downstream.

### Resilience, Zero-Hardcoding & Observability
* **No magic values in functions.** Paths, URLs, ports, thresholds, batch sizes, retries, and timeouts live in typed config (`dataclass` / `Pydantic`), config files, or env vars with documented defaults.
* **No bare `except:` / silent swallowing.** Re-raise with context (`raise DomainError(...) from exc`) or log structured diagnostics; never `pass` a failure.
* **Mandatory timeouts + bounded retries** on every network call, subprocess, or lock — a hung dependency must not stall the app.
* **Structured, runtime-toggleable logging** (`logging.getLogger(__name__)`; levels via `--log-level` / `LOG_LEVEL`). Log milestones, stage transitions, and external commands invoked — secrets redacted.

### Modular Layering & SOLID/DRY
* Split into cohesive layers (`src/<pkg>/io/`, `core/`, `models/`, `cli/`) connected by typed contracts (`dataclasses` / `TypedDict` / `Pydantic`), not deeply nested untyped dicts.
* Apply SOLID: one reason to change (SRP); extend via composition/strategies rather than rewrites (OCP); honor base contracts (LSP); small client-specific interfaces (ISP); inject dependencies — clients, paths, clocks, configs — into logic (DIP).

### Separated Unit & Integration Tests (`pytest`)
* **Unit** (`tests/unit/test_<module>.py`): one module in isolation, all I/O mocked or `tmp_path`-injected, runs offline in milliseconds.
* **Integration** (`tests/integration/test_<workflow>.py`): real end-to-end interactions in their own files so slow suites run independently.
* One-way dependency: tests import production; production never imports tests; no test code lives in `src/`.
* Cover the happy path, boundaries (empty / `None` / min-max), and assert (`pytest.raises`) that invalid inputs/outputs raise the expected exceptions.

### Full Documentation & Hardened Security
* Docstrings on every public module/class/function including raised exceptions; reserve inline comments for non-obvious invariants only.
* Redact `Authorization` headers, tokens, and PII from logs, tracebacks, and code-record archives.
* Loading third-party models/artifacts (Hugging Face, NVIDIA NIM, weights): set `trust_remote_code=False`, prefer `safetensors` over `pickle`/`.bin`, pin exact package versions and model revisions, and enforce TLS (`verify=True`) with explicit timeouts.

---

## Logging (clarification)

"Logging" means **intentional, leveled, runtime-toggleable** output — it does *not* require a log file and does *not* ban `print()`. In POC/Quick mode a `print()` behind a verbosity flag is fine. In Production mode, use the `logging` module so levels change without editing code. Either way: no raw, un-toggleable debug noise, and never log secrets.

---

## Pre-Completion Checklist

**Every task (Core):**
1. Zero secrets/tokens/unsafe deserializers anywhere; credentials from env only.
2. I/O is separated from core logic.
3. Top docstring + type hints on public signatures.
4. At least one happy-path test.
5. Diff is minimal, with zero unrelated formatting churn.
6. Any trade-off or corner-cut was surfaced to the human, not decided silently.

**Production mode adds:**
7. All inputs validated at entry; outputs verified before return/write.
8. Zero hardcoded paths/thresholds/timeouts — externalized into typed config.
9. External calls have explicit timeouts + bounded retries; no bare `except:`.
10. Runtime-toggleable structured logging traces stages and external commands.
11. `tests/unit/` and `tests/integration/` separated; boundary + `pytest.raises` cases covered.
12. Every public function has a docstring + type hints; model/artifact loading is pinned and safe.
