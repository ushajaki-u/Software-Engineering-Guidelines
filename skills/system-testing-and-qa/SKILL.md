---
name: system-testing-and-qa
description: Enforce a calibrated, multi-layer test architecture (unit, integration, system/HIL, and AI evals), strict file separation, black-box boundary/fault-injection testing, performance/resource budgets, AI accuracy/safety guardrails, and requirements traceability (PRD -> Jira -> Code -> Test) across software, embedded/automotive, and AI systems. Applied at a declared rigor level (POC vs. Production) so quick work stays fast and real systems get full V-model coverage.
---

# System Testing, QA & Bidirectional Traceability

> **Status: work in progress.** Tiered rigor is in place; the automotive-specific examples will be generalized further over time.

All test suites—deterministic software, hardware-software interfaces (Android Automotive / VHAL / CAN), or non-deterministic AI—follow structural separation, measurable pass/fail thresholds, and requirements traceability, **scaled to a declared rigor level**.

## Rigor Mode (decide first)

* **POC / Quick (default):** Apply the **Always-On Core** only — enough to trust the result, no heavyweight process.
* **Production:** Shared, scheduled, user-facing, or **safety-critical** (medication/allergen logic, vehicle control, anything a person relies on). Apply the Core **plus** the full Production Tier.
* **Choosing:** Default to POC. Escalate on the human's cue or when the system is shared/safety-critical. **Announce the active mode at the start of a testing task; ask if unsure.**

---

## Always-On Core (both modes — cheap, non-negotiable)

* **Tests live outside production code.** Never put test functions, mocks, or `if __name__ == "__main__":` harnesses in `src/` or `app/`. Tests go under `tests/`.
* **At least a happy path + one boundary/negative test** on the core logic — prove it works *and* fails safely.
* **Fixtures in files, not inline.** Golden datasets and sample payloads live in `tests/fixtures/` or `tests/datasets/`.
* **AI components get a minimal eval:** a small versioned golden set for accuracy, plus one safety/clamping check (reject out-of-range or prompt-injected output). Even a POC verifies the model isn't silently unsafe.

---

## Production Tier (adds on top of the Core)

### 1. Full Test-Layer Separation
* **`tests/unit/` (white-box):** single class/function in milliseconds, all I/O (hardware, VHAL/IPC, network, filesystem) mocked or injected.
* **`tests/integration/` (grey-box):** real serialization, IPC/Binder calls, service boundaries, and API contracts across modules or stubbed subsystems.
* **`tests/system/` (black-box / HIL):** the compiled build against real or Hardware-in-the-Loop interfaces, strictly via external inputs and observable outputs (UI events, CAN/VHAL signals, audio/actuator states).
* **`tests/evals/` (AI/ML):** LLM/voice/ML components against versioned golden datasets for accuracy, hallucination/clamping bounds, latency percentiles, and prompt-injection resistance.

### 2. Mandatory Parameter Coverage (where applicable)
1. **Functional & state-machine transitions** across valid and invalid lifecycle states (ignition `OFF -> ACC -> RUN -> CRANK`, audio-focus ducking, foreground/background).
2. **Hardware-software interface & timing budgets** (e.g., tap -> VHAL signal -> physical response `< 200ms`), debouncing, and ECU/service timeout/disconnect behavior.
3. **Negative testing & fault injection:** service crashes (`am crash`), bus/network drop-offs, low-memory kills, corrupted cache; verify graceful degradation without bootloops.
4. **Power lifecycle & persistence:** cold boot, Suspend-to-RAM (sleep/wake), cranking voltage dips, factory reset; user presets persist across cycles.
5. **Non-functional ceilings:** startup times, UI frame drops, memory leaks over soak runs, CPU/thermal caps, audio buffer underruns.
6. **AI / non-deterministic guardrails:** deterministic output clamping before actuators; offline/degraded fallback; statistical gates (e.g., intent accuracy `>= 97%`, P95/P99 latency budgets, zero safety/jailbreak failures across the golden dataset).

### 3. 100% Bidirectional Traceability (V-Model)
Maintain an auditable chain: **PRD Requirement -> Jira -> Implementation -> Test Case -> Result.**
* Tag every test with its atomic `REQ-*` ID and Jira key — `@pytest.mark.req("REQ-HVAC-001")` / `@pytest.mark.jira("PROJ-142")`; JUnit `@Requirement` / `@Jira`.
* **Zero orphan tests, zero untested requirements:** every `REQ-*` maps to at least one positive and one negative/boundary test; no test exists without a valid requirement reference.
* **Structured test docstrings:** traceability IDs, preconditions/state, input/stimulus, expected observable output + tolerance.

---

## Pre-Completion Checklist

**Every task (Core):**
1. Test code is outside `src/`/`app/`.
2. Happy path + at least one boundary/negative case on the core logic.
3. Fixtures / golden data in files, not hardcoded inline.
4. AI components: a minimal accuracy eval + one safety/clamping check.

**Production adds:**
5. `tests/unit` / `integration` / `system` / `evals` separated into dedicated directories.
6. Every test references an atomic `REQ-*` ID (and Jira key where provided).
7. Fault-injection/recovery and the six parameter dimensions covered where applicable.
8. System/AI tests assert quantitative budgets (latency `ms`, memory/CPU, accuracy `%`, clamping bounds) rather than vague checks.

## References & Further Reading

- **Testing AI-Generated Code: The Playbook for Engineering Leaders (Globalbit):** https://globalbit.co.il/blog/testing-ai-generated-code-playbook
- **A Philosophy of AI Coding (Paul Simmering):** https://simmering.dev/blog/a-philosophy-of-ai-coding/
- **The AI-Native SDLC Playbook (Anthropic):** https://claude.com/resources/articles/the-ai-native-sdlc-playbook
- **Software Testing Technique Drill (Koichi Akiyama — Equivalence Partitioning & Boundary Value Analysis)**
