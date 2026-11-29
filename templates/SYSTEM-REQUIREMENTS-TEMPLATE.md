# System Requirements Specification (SyRS): <System / Feature Name>

> **Status: early draft — work in progress.**
> **Scope note:** This is an *engineering / system* requirements spec (V-model, traceable, measurable). It is **not** a product-facing PRD — it does not cover personas, the user problem, opportunity sizing, or success metrics. A separate **product PRD template** (user → problem → outcome → metric → scope) is planned.

| Metadata | Value |
| :--- | :--- |
| **Document ID** | `SYSREQ-<DOMAIN>-001` |
| **Status** | Draft / In Review / Approved |
| **Owner** | `<Your Name>` |
| **Target Platform** | e.g., Android Automotive OS (AAOS) / IVI / Python Service |
| **Work Management Epic** | `[PROJ-100](https://your-jira-instance/browse/PROJ-100)` |

---

## 1. Overview & System Context

* **Problem Statement:** Briefly describe what user or vehicle problem this solves.
* **System Boundaries & Interfaces:** List the subsystems involved (e.g., Android APK UI, `CarPropertyManager` / VHAL, CAN/LIN Bus, On-Device/Cloud AI Model).
* **Out of Scope:** Explicitly state what this spec does **not** cover.

---

## 2. System States & Preconditions

Define the valid operational states referenced by requirements below:

* **`STATE-BOOT`:** Cold boot initialization (`< 3.5s` to interactive UI).
* **`STATE-RUN`:** Ignition in `RUN`; full hardware and VHAL communication active.
* **`STATE-STR`:** Suspend-to-RAM (sleep/wake lifecycle).
* **`STATE-OFFLINE`:** Cellular/Wi-Fi disconnected (tunnel/dead-zone mode).

---

## 3. Atomic Functional Requirements (Traceable)

> **Authoring Rule:** Every requirement must have a unique ID (`REQ-<SUBSYSTEM>-###`), test one single behavior, specify preconditions, and define a measurable pass/fail criterion.

### `REQ-<SUBSYSTEM>-001`: <Short Title>
* **Jira Story:** `PROJ-101`
* **Precondition / State:** `STATE-RUN`
* **Requirement:** When `<trigger/input>` occurs, the system shall `<observable action>` within `<latency budget, e.g., 150ms>`.
* **Boundary / Clamping Rule:** Valid input range is `[min, max]`; values outside this range must be rejected/clamped with error code `<ERR_CODE>`.
* **Verification Level:** Unit (`SWE.4`), Integration (`SWE.5`), System/HIL (`SYS.3`)

### `REQ-<SUBSYSTEM>-002`: <Short Title>
* **Jira Story:** `PROJ-102`
* **Precondition / State:** `STATE-RUN` -> `STATE-STR` -> `STATE-RUN`
* **Requirement:** User configuration `<setting_name>` must persist across Suspend-to-RAM and cold ignition cycles with zero data corruption.
* **Verification Level:** Integration (`SWE.5`), System/HIL (`SYS.3`)

---

## 4. Non-Functional, Performance & Fault-Tolerance Requirements

### `REQ-NFR-001`: End-to-End Latency & Resource Budget
* **Jira Story:** `PROJ-110`
* **Requirement:** Cold APK startup shall complete in `<= 2500ms`; steady-state RSS memory shall not exceed `180 MB` over a `24-hour` soak test.
* **Verification Level:** System/HIL (`SYS.3`)

### `REQ-NFR-002`: Fault Injection & Graceful Recovery
* **Jira Story:** `PROJ-111`
* **Requirement:** If the underlying VHAL/hardware service crashes or disconnects mid-operation, the application shall log a structured `ERROR` event, display a non-blocking status indicator within `500ms`, and automatically reconnect without crashing or requiring a reboot.
* **Verification Level:** Integration (`SWE.5`), System/HIL (`SYS.3`)

---

## 5. AI / ML Accuracy & Safety Guardrail Requirements *(Include if AI-enabled)*

### `REQ-AI-001`: Intent Accuracy & Latency
* **Jira Story:** `PROJ-120`
* **Requirement:** Against Golden Dataset `v1.0` (`N >= 500` utterances/prompts), intent classification accuracy shall be `>= 97.0%` with P95 end-to-end latency `<= 800ms`.
* **Verification Level:** AI Eval (`tests/evals/`)

### `REQ-AI-002`: Deterministic Actuator Safety Clamping & Offline Fallback
* **Jira Story:** `PROJ-121`
* **Requirement:** All AI-generated vehicle commands must pass through a deterministic schema and range validator before VHAL dispatch; `100%` of out-of-bounds or prompt-injected commands must be blocked. In `STATE-OFFLINE`, on-device fallback must handle core HVAC/Audio commands within `500ms`.
* **Verification Level:** Unit (`SWE.4`), AI Eval (`tests/evals/`), System/HIL (`SYS.3`)

---

## 6. Traceability Matrix (Living Checklist)

| Requirement ID | Jira Key | Implementation Module (`src/`) | Test File & ID (`tests/`) | Status |
| :--- | :--- | :--- | :--- | :--- |
| `REQ-<SUBSYSTEM>-001` | `PROJ-101` | `src/...` | `tests/system/test_...` | Planned |
| `REQ-<SUBSYSTEM>-002` | `PROJ-102` | `src/...` | `tests/system/test_...` | Planned |
| `REQ-NFR-001` | `PROJ-110` | `src/...` | `tests/system/test_...` | Planned |
| `REQ-NFR-002` | `PROJ-111` | `src/...` | `tests/integration/test_...` | Planned |
| `REQ-AI-001` | `PROJ-120` | `src/...` | `tests/evals/test_...` | Planned |
| `REQ-AI-002` | `PROJ-121` | `src/...` | `tests/evals/test_...` | Planned |
