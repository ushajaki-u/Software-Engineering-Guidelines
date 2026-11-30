---
name: responsible-ai-ux
description: Enforce risk-tiered Responsible AI UX patterns whenever designing, building, or reviewing user interfaces, dashboards, charts, data visualizations, or AI-powered frontend components. Ensure transparency, data provenance, explainability, uncertainty communication, human oversight, accessibility, and structured feedback proportional to potential harm.
---

# Responsible AI UX

Design interfaces that make system limitations, evidence, uncertainty, and human control understandable and actionable, proportional to the potential harm of an incorrect result.

Apply Responsible AI principles at the UX layer so users can understand system behavior, inspect supporting evidence, recognize uncertainty, override errors, and submit structured feedback without cluttering low-risk screens.

## When to Use

- Designing, building, or reviewing web apps, mobile screens, dashboards, or data visualizations.
- Creating interfaces backed by AI models, LLMs, OCR, machine learning, or automated classification.
- Building UIs involving sensitive social or demographic data.
- Designing safety-critical workflows involving food allergens, medication excipients, clinical decision support, financial decisions, or legal decisions.
- Reviewing existing interfaces for transparency, usability, and responsible AI practices.

## Steps

### 1. Assess the Interface Risk Tier

Before writing UI code or wireframes, assess the potential harm caused by an incorrect, incomplete, or misleading result.

Classify risk at the feature or workflow level, not necessarily at the application level.

Use the highest credible harm scenario when determining the tier.

- **Tier 1 (Low Risk - General Statistics & Internal Tools):** Routine operational dashboards or non-sensitive metrics where errors cause minor inconvenience.
- **Tier 2 (Medium Risk - Sensitive or Societal Data):** Demographics, equity/bias metrics, or aggregated public records where missing context, incomplete data, or over-generalization can mislead users.
- **Tier 3 (High Risk - Safety-Critical & Health):** Food allergens, allergens in medications/excipients, clinical decision support, or financial/legal decisions where a false negative or blind trust can cause serious harm or death.

Reassess the risk tier when functionality, data sources, or user workflows change.

### 2. Identify the Decision Mechanism

Clearly distinguish how a result was produced. Do not imply that a system uses AI when it relies on deterministic rules or database lookups.

Use appropriate labels:

| Mechanism | Suggested UX disclosure |
|---|---|
| Deterministic logic | Rule-Based Result |
| Direct database match | Verified Source Match |
| AI/ML inference | AI-Assisted Inference |
| Incomplete or unavailable evidence | Unable to Determine |

Additional requirements:

- Distinguish verified source matches from inferred classifications.
- Never present an inference as a verified fact.
- Do not use AI terminology as a marketing label when the underlying functionality is rule-based.
- Explain the decision mechanism when it materially affects how users should interpret a result.

### 3. Apply Tier-Specific UX Requirements

#### Tier 1: Standard Clean UX

- Display a subtle data source label and last-updated timestamp in the footer or card header.
- Show relevant data-quality limitations.
- Keep the interface uncluttered.
- Avoid unnecessary warning banners or multi-step review modals.

#### Tier 2: Sensitive Data Guardrails (Includes Tier 1)

- **Methodology & Coverage Notes:** Add a visible tooltip or information drawer explaining data collection scope, sample gaps, and known underreporting.
- **Neutral Framing:** Use objective labels and disaggregated views rather than single reductive averages that hide disparities.
- **Missing Data Visibility:** Explicitly render "Data Unavailable" or sample-size caveats instead of silently dropping gaps.
- **Contextual Interpretation:** Explain what the data does and does not establish. Avoid implying causation from correlation.

#### Tier 3: Safety-Critical & Allergen/Medication UX (Includes Tiers 1 & 2)

- **Clear AI & Scope Disclosure:** Display an appropriate classification badge (for example, "AI-Assisted Inference" or "Rule-Based Result") alongside a concise boundary statement explaining what the tool does not cover, such as cross-contamination, unverified formulations, or inactive ingredient changes.

- **Data Provenance & Explainability ("Show Your Work"):** Never display a bare "Safe" or "Allergen-Free" verdict. Provide inline evidence or an expandable "Why this result?" drawer pointing directly to the exact source document, ingredient line, NDC/label version, or matched derivative/alias.

- **Confidence & Uncertainty Calibration:** Distinguish verified database matches from model inferences (for example, "Verified Label Match" versus "Inferred Derivative - Verify Physical Label"). Surface prominent warnings when input data is incomplete, low-confidence, or outdated. Avoid absolute guarantees such as "100% Safe."

- **Human-in-the-Loop Override & Direct Lookup:** Give users explicit controls to flag, confirm, or override classifications. Keep a direct non-AI filter/search path accessible so users can inspect raw records independently.

- **Actionable User Feedback Loop:** Include a persistent, low-friction feedback control with structured issue tags such as:
  - Missed allergen
  - False positive
  - Outdated label
  - Incorrect classification
  - Unclear source
  - Other

  Allow optional notes.

- **Fail-Safe Degradation:** When confidence is low, evidence is incomplete, or a service fails, default to a cautionary prompt instructing users to inspect physical packaging, medication monographs, or pharmacist/manufacturer documentation manually.

- **No Unsupported Safety Conclusions:** Do not equate absence of a database match with absence of an allergen. Clearly distinguish "Not Found in Available Data" from "Verified Absence."

### 4. Apply Progressive Disclosure

Make essential information visible without overwhelming users.

- Display critical warnings and limitations directly in the relevant workflow.
- Put supporting evidence, methodology, and additional details behind expandable sections such as "Why this result?"
- Keep critical safety information accessible without requiring users to navigate multiple screens.
- Provide direct access to underlying records when appropriate.
- Avoid excessive warnings that create alert fatigue.

The objective is to make important information discoverable at the moment a user needs it.

### 5. Apply Accessibility & Usability Principles

Responsible AI interfaces must be understandable and usable by people with different abilities and levels of technical knowledge.

- Never communicate risk through color alone.
- Use plain language rather than unexplained AI terminology.
- Provide keyboard-accessible controls and navigation.
- Ensure sufficient text contrast and readable typography.
- Use clear labels for warnings, uncertainty, and unavailable information.
- Make feedback and override controls easy to locate and operate.
- Avoid interfaces that require users to understand machine learning to interpret results.

### 6. Perform a Risk-Based UX Review

Before approving an interface, review it against the applicable risk tier.

**General checks:**
- [ ] Is the data source identified?
- [ ] Is the last-updated timestamp visible where relevant?
- [ ] Are missing or incomplete data clearly represented?
- [ ] Can users understand how results are generated?

**Additional Tier 2 checks:**
- [ ] Are methodology and coverage limitations accessible?
- [ ] Are labels neutral and objective?
- [ ] Are sample-size limitations and missing data visible?

**Additional Tier 3 checks:**
- [ ] Is the decision mechanism clearly disclosed?
- [ ] Are scope limitations visible?
- [ ] Can users inspect the exact evidence behind a result?
- [ ] Are verified matches distinguished from inferences?
- [ ] Is uncertainty clearly communicated?
- [ ] Can users flag or correct classifications?
- [ ] Is a direct non-AI lookup available?
- [ ] Is there an actionable feedback mechanism?
- [ ] Does the interface fail safely when evidence or services are unavailable?
- [ ] Does it avoid unsupported "Safe" or "Allergen-Free" conclusions?

## Gotchas

- **Do not apply Tier 3 banners to Tier 1 charts:** Keep simple metrics clean so users do not develop alert fatigue.
- **Do not misrepresent the decision mechanism:** Rule-based logic is not AI-assisted inference.
- **Never show an unverified "Safe" badge in Tier 3:** In food allergen and medication workflows, a false negative can be life-threatening.
- **Do not confuse missing data with negative results:** No database match does not mean no allergen is present.
- **Do not hide critical warnings behind tooltips:** Essential safety information must be immediately visible.
- **Do not overwhelm users:** Use progressive disclosure for supporting information.
- **Do not rely on color alone:** Risk and uncertainty must be communicated through text and accessible visual indicators.
- **Keep scope strictly at the UX layer:** Focus on visual hierarchy, copy, interactive controls, evidence presentation, and user feedback flows rather than backend model training or compliance paperwork.

## Guiding Principle

Responsible AI UX is not about adding warning banners everywhere.

It is about ensuring users understand what the system knows, what it does not know, how it reached a conclusion, and when human verification is necessary.

The higher the potential harm of an incorrect result, the greater the transparency, evidence, uncertainty disclosure, and human oversight required.
