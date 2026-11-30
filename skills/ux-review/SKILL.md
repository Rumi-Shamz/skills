---
name: ux-review
description: >-
  Review the UX of an existing screen, flow, store or tool: usability, friction, cognitive load, trust, and
  (for shops) conversion and order value. Use when the user asks for a UX review, usability or heuristic
  evaluation, a conversion/CRO audit, or a checkout, onboarding or mobile review. Not for designing new UI
  (use frontend-design).
---

# UX review

One entry point; the detailed checklists live in `references/`. Load only the ones that fit.

## 1. Pick the checklists

| What is reviewed | Load |
|---|---|
| Any software (default) | `general-software.md`, plus `heuristic-eval.md` |
| Developer tools, CLIs, IDEs | `developer-tool-ux-review.md` |
| AI agents and assistants | `ai-agent-ux-review.md`, `trust-and-transparency.md` |
| First-run experience | `onboarding-review.md` |
| Dense or complex screens | `cognitive-load-review.md` |
| Online shop, general | `ecommerce-ux-review.md`, `ecommerce-conversion-friction.md`, `ecommerce-information-hierarchy.md`, `ecommerce-cta-optimization.md` |
| Shop on mobile | `mobile-ecommerce-ux-review.md`, `mobile-aov-maximization.md` |
| Checkout | `checkout-flow-optimization.md` |
| Subscriptions | `subscription-ux-review.md` |
| Shopify | `shopify-ux-review.md`; theme code: `shopify-theme-review.md` |
| WooCommerce | `woocommerce-ux-review.md`; theme/plugin code: `woocommerce-code-and-theme-review.md` |
| Full client-ready shop audit | `conversion-audit.md` (it pulls in the shop checklists itself) |

Ask what is being reviewed only if the request doesn't say. Use at most 3–4 checklists per review.

## 2. Look at the real thing
Review what the user actually sees: run the app, open the page, or use screenshots the user gave. If you can only
read code, say so: findings from code alone are guesses about the experience.

## 3. Report
- Findings ordered by impact on the user (and on revenue, for shops), not by checklist order.
- Each finding: where (screen/step), what happens, why it hurts, a concrete fix, and the effort (S/M/L).
- Separate observed problems from suspicions you couldn't check.
- End with the 3 changes worth doing first.

Client stores can involve real customer data: use test accounts and fixtures, never real orders or customer
details in screenshots or notes.
