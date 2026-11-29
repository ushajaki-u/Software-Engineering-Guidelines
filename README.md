# Software Engineering Guidelines

A growing library of **skills** that encode the engineering and delivery standards I hold myself — and any LLM I build with — to. Each skill is a self-contained `SKILL.md` that an AI coding assistant (Claude Code, or any agent that reads `.claude/skills` / `.agents/skills`) loads and applies automatically.

These aren't generic best-practice dumps. They're distilled from real experience as a software engineer, architect, and team lead shipping production code — turned into rules an LLM can actually follow, so the code we write *together* is code I can trust.

## Why this exists

When you build with an LLM, it produces plausible-but-wrong code constantly. Discipline — separation of concerns, input/output validation, tests, zero hardcoded secrets — isn't ceremony; it's how you *verify* what you built. These skills make that discipline the default instead of an afterthought.

## Skills

### ✅ `clean-software-architecture` — available
Production-grade engineering hygiene, applied at a **calibrated rigor level** so it never over-engineers a quick spike or under-protects real code:

- **Rigor Mode:** default to POC/Quick; escalate to Production when the code is shared, scheduled, user-facing, or safety-critical; announce the active mode; ask when unsure.
- **Always-On Core (every task):** zero secrets (env vars only), safe execution, separation of I/O from logic, surgical diffs, a docstring + type hints, one happy-path smoke test.
- **Production Tier (adds on top):** fail-fast input/output validation; resilience (timeouts, bounded retries, no bare `except`, typed config); separated `tests/unit` + `tests/integration`; toggleable structured logging; SOLID/DRY layering; hardened model/artifact loading.

→ [`skills/clean-software-architecture/SKILL.md`](skills/clean-software-architecture/SKILL.md)

### 🚧 `system-testing-and-qa` — available (work in progress)
Calibrated multi-layer test architecture (unit / integration / system-HIL / AI evals), fault injection, quantitative budgets, and PRD→Jira→Code→Test traceability — **tiered POC vs. Production** so quick work stays fast and real systems get full V-model coverage.

→ [`skills/system-testing-and-qa/SKILL.md`](skills/system-testing-and-qa/SKILL.md)

### 🚧 `ux-design-principles` — early draft
The Laws of UX (Common Region, Hick's, Fitts's, Jakob's, Miller's) with concrete implementation specs. Trade-off arbitration between laws and framework-applicability notes still to come.

→ [`skills/ux-design-principles/SKILL.md`](skills/ux-design-principles/SKILL.md)

## Templates

### 🚧 System Requirements Spec (SyRS) — early draft
A V-model engineering requirements template: atomic traceable `REQ-*` requirements, system states, NFRs, and AI safety guardrails. *Not* a product PRD — a product-facing PRD template is planned separately.

→ [`templates/SYSTEM-REQUIREMENTS-TEMPLATE.md`](templates/SYSTEM-REQUIREMENTS-TEMPLATE.md)

## Roadmap

- **Product PRD template** — user → problem → outcome → metric → scope (the PM-facing counterpart to the SyRS above)
- **`project-management`** — delivery, planning, and execution standards
- **`product-management`** — product discovery, scoping, and roadmap standards

> ⚠️ Several skills and templates here are **early drafts / work in progress** — check the status line at the top of each file.

## Using a skill

Drop a skill folder into your repository so your AI assistant auto-loads it:

```
your-repo/
├── .claude/skills/clean-software-architecture/SKILL.md   # Claude Code
└── .agents/skills/clean-software-architecture/SKILL.md   # other agents
```

The assistant reads the skill's `description`, decides when it applies, and follows its rules on relevant tasks.

## License

See [LICENSE](LICENSE).
