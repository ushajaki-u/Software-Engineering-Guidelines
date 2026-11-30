---
name: responsible-ai-ux
description: Enforce risk-tiered Responsible AI UX patterns (disclosures, data provenance/explainability, uncertainty indicators, human overrides, and structured user feedback) whenever designing, building, or reviewing user interfaces, dashboards, charts, or AI-powered frontend components, especially for high-stakes domains like food allergens and medications.
---
# Responsible AI UX

Apply risk-proportional Responsible AI interface patterns at the UX layer so users understand AI limitations, inspect underlying evidence, override errors, and submit structured feedback without cluttering low-risk screens.

## When to Use

- Designing, building, or reviewing web apps, mobile screens, dashboards, data visualizations, or frontend components
- Creating interfaces backed by AI models, LLMs, OCR, or automated classification
- Building UIs involving sensitive social/demographic data or safety-critical domains such as food allergens, medication excipients, or health decisions

## Steps

### 1. Classify the Interface Risk Tier

Before writing UI code or wireframes, determine the highest applicable risk tier based on the domain and potential harm of an error:

- **Tier 1 (Low Risk - General Stats & Internal Tools):** Routine operational dashboards or non-sensitive metrics where errors cause minor inconvenience.
- **Tier 2 (Medium Risk - Sensitive or Societal Data):** Demographics, equity/bias metrics, or aggregated public records where missing context or over-generalization can mislead users.
- **Tier 3 (High Risk - Safety-Critical & Health):** Food allergens, food allergens in medications/excipients, clinical decision support, or financial/legal decisions where a false negative or blind trust can cause physical harm or death.

### 2. Apply Tier-Specific UX Requirements

#### Tier 1: Standard Clean UX

- Display a subtle data source label and last-updated timestamp in the footer or card header.
- Keep the interface uncluttered; omit heavy warning banners or multi-step review modals.

#### Tier 2: Sensitive Data Guardrails (Includes Tier 1)

- **Methodology & Coverage Notes:** Add a visible tooltip or info drawer explaining data collection scope, sample gaps, and known underreporting.
- **Neutral Framing:** Use objective labels and disaggregated views rather than single reductive averages that hide disparities.
- **Missing Data Visibility:** Explicitly render "Data Unavailable" or sample-size caveats instead of silently dropping gaps.

#### Tier 3: Safety-Critical & Allergen/Medication UX (Includes Tiers 1 & 2)

- **Clear AI & Scope Disclosure:** Display an explicit badge (for example, "AI-Assisted Analysis") alongside a concise boundary statement clarifying what the tool does not cover (for example, cross-contamination, unverified formulations, or inactive ingredient changes).
- **Data Provenance & Explainability ("Show Your Work"):** Never display a bare "Safe" or "Allergen-Free" verdict alone. Provide inline citations or an expandable "Why this result?" drawer pointing directly to the exact source document, ingredient line, NDC/label version, or matched derivative/alias.
- **Confidence & Uncertainty Calibration:** Distinguish verified database matches from model inferences (for example, "Verified Label Match" vs. "Inferred Derivative - Verify Physical Label") and surface prominent warnings when input data is incomplete, low-confidence, or outdated. Avoid absolute guarantees like "100% Safe."
- **Human-in-the-Loop Override & Direct Lookup:** Give users explicit controls to flag, confirm, or override AI classifications, and keep a direct non-AI filter/search path accessible so users can inspect raw records independently.
- **Actionable User Feedback Loop:** Include a persistent, low-friction feedback control (such as thumbs up/down with structured issue tags like "Missed allergen," "False positive," "Outdated label," or "Unclear source" plus optional notes).
- **Fail-Safe Degradation:** When confidence is low or a service fails, default to a cautionary prompt instructing the user to inspect the physical packaging, monograph, or pharmacist/manufacturer documentation manually.

## Gotchas

- **Do not apply Tier 3 banners to Tier 1 charts:** Keep simple metrics clean so users do not develop alert fatigue.
- **Never show an unverified "Safe" badge in Tier 3:** In food allergen and medication workflows, a false negative is life-threatening; always pair status indicators with source provenance and a manual verification reminder.
- **Keep scope strictly at the UX layer:** Focus on visual hierarchy, copy, interactive controls, and user feedback flows rather than backend model training or compliance paperwork.
