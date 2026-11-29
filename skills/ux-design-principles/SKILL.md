---
name: ux-design-principles
description: Apply foundational Laws of UX (including Law of Common Region, Proximity, Similarity, Hick's Law, Fitts's Law, Jakob's Law, Miller's Law, and Cognitive Load reduction) whenever designing, reviewing, or building user interfaces, web apps, mobile/automotive screens, or frontend components.
---

# UX Design Principles (Laws of UX)

> **Status: early draft — work in progress.** Still to add: how to arbitrate trade-offs *between* the laws (e.g., Hick's fewer-choices vs. discoverability), and applicability notes for component frameworks like Streamlit where fine pixel control is limited.

Apply proven cognitive and perceptual UX laws to create intuitive, scannable, low-friction interfaces across web, mobile, and embedded/automotive screens.

## When to Use

- Designing or reviewing UI layouts, wireframes, dashboards, forms, or navigation flows
- Writing or refactoring frontend components (HTML/CSS, React, Android XML/Compose, SwiftUI)
- Auditing existing screens for visual clutter, unclear grouping, or high cognitive load

## Core UX Laws & Implementation Rules

### 1. Law of Common Region
- **Principle:** Elements tend to be perceived as groups if they share an area with a clearly defined boundary.
- **How to Apply:**
  - Group related controls, metrics, or form inputs inside distinct containers using subtle background fills, borders, or cards (`border-radius`, `padding`, `1px` hairline border, or tonal surface elevation).
  - Keep unrelated actions outside the boundary so users immediately distinguish separate functional zones (for example, separating playback controls from system settings, or primary form fields from destructive account actions).
  - Avoid over-nesting boxes inside boxes; prefer clean whitespace and subtle surface contrast over heavy borders.

### 2. Law of Proximity & Law of Similarity
- **Proximity:** Place related labels, inputs, and helper text close together (`4px-8px`), while separating distinct groups with wider spacing (`24px-32px`).
- **Similarity:** Give elements with the same function identical visual styling (color, shape, typography, icon weight), and reserve distinct styling for primary actions or alerts.

### 3. Hick's Law & Progressive Disclosure
- **Principle:** Decision time increases logarithmically with the number and complexity of choices.
- **How to Apply:**
  - Limit primary choices per screen or toolbar to essential actions; move secondary or advanced options behind progressive disclosure (accordions, overflow menus, "Advanced" drawers).
  - On high-attention or safety-critical interfaces (such as automotive/in-vehicle displays), surface only top-level glanceable actions and eliminate deep nested menus.

### 4. Fitts's Law (Touch & Pointer Ergonomics)
- **Principle:** The time to acquire a target is a function of the distance to and size of the target.
- **How to Apply:**
  - Size interactive touch targets to at least `44x44px` (mobile/web) or `48x48dp+` (automotive/touchscreen) with adequate spacing (`>= 8px`) to prevent mis-taps.
  - Place primary actions within easy reach of the user's natural resting position and keep destructive actions separated from frequent controls.

### 5. Jakob's Law & Consistency
- **Principle:** Users spend most of their time on other products and expect your interface to work the same way familiar patterns do.
- **How to Apply:**
  - Follow standard platform conventions for navigation placement, iconography, form validation, and keyboard/touch gestures rather than inventing novel interaction models without clear benefit.

### 6. Miller's Law & Visual Hierarchy
- **Principle:** Working memory holds roughly 7 (+/- 2) chunks of information at once.
- **How to Apply:**
  - Chunk long lists, multi-step forms, and dense data tables into scannable groups using clear headings, whitespace, and visual hierarchy (primary heading, supporting metadata, muted secondary details).

## UI Review & Build Checklist

Before finalizing any UI design or frontend code, verify:

1. **Common Region:** Are related elements enclosed in clear, uncluttered visual boundaries without excessive nested borders?
2. **Proximity & Similarity:** Is internal group spacing noticeably tighter than external spacing between groups, and do peer actions share consistent styling?
3. **Choice Reduction:** Are primary actions immediately obvious with secondary complexity tucked behind progressive disclosure?
4. **Target Sizing:** Do all buttons, toggles, and inputs meet minimum touch-target dimensions and safe spacing?
5. **Visual Hierarchy:** Can a user scan the screen in under 3 seconds and identify the primary purpose, current state, and main call to action?

## Gotchas

- Do not draw heavy borders around every individual element; use tonal surface shifts and generous padding so common regions feel cohesive rather than boxed-in.
- Do not rely on color alone to communicate state or grouping; pair color with boundaries, iconography, and clear text labels for accessibility.

## References & Further Reading

- **Laws of UX — Law of Common Region (Jon Yablonski):** https://lawsofux.com/law-of-common-region/
- **Laws of UX (Full Index & Book):** https://lawsofux.com/
