---
name: untitled-taste
description: Shared design bar for every untitledfolderr.co folder. Use when building, reviewing or polishing any screen, page or section, or when asked to "review the design", "check this screen" or "is this good enough".
---

# untitled-taste

One shared bar, many brands. This skill holds the method and the quality bar. Each folder owns its look: colors, type, imagery and motion live in that folder's tokens and `docs/design/brand.md`. Never apply one folder's brand to another.

## References step
Every app or website starts with a references thread. Publish the reference board from `tooling/reference-board/` (see its README), with this project's areas. Collect, discuss and file references before writing `brand.md`.

## Before building
1. Read the folder's `docs/design/brand.md`, `principles.md` and tokens. If brand.md is empty, ask for a direction before inventing one.
2. Find the one bright element of the screen: the content people came for (a photo, a chart, a document). Everything else is quiet chrome.

## The bar
- Components read tokens only. No raw colors, sizes or radii.
- Tokens use shadcn's names (`background`, `foreground`, `primary`, `muted-foreground`, …). A brand changes values, never names.
- No user-facing string in a component: every one comes from the locale message files, and the app offers a language choice. Dev-facing text (code, comments, docs) is in English.
- Theme follows the device by default (class-based dark mode, `system` default) with Light and Dark as overrides. Check both.
- One primary action per screen, one secondary at most.
- Accessible by default: WCAG 2.2 AA, visible focus, labels on every control, contrast checked in light and dark.
- Thumbs first on mobile: targets at least 44px, no hover-only features.
- Forms: right input types, paste allowed, errors next to the field, nothing lost on back.
- State that people share (filters, tabs, search) lives in the URL.
- Motion explains a change, is interruptible, and stops under `prefers-reduced-motion`.
- Copy: short, plain, confident, in the user's language. No random capitals, no hustle talk, no emoji labels.
- No slop: no purple gradients, glows, glassmorphism by default, or screens that could belong to any product.

## Review, in this order
1. **Components:** each one uses the right primitive (Radix via shadcn) and keeps its keyboard and ARIA behavior.
2. **Interaction:** run `web-design-guidelines` on the changed files and fix what it finds.
3. **Finish gate:** would this screen be mistaken for another product? Name what makes it this product's. If nothing does, it fails.
4. **Visual pass:** run `unslop` and fix what it finds.
5. **Record:** save before and after screenshots and findings to the folder's `docs/design/reviews/YYYY-MM-DD-<screen>.md`.

Report a pass or fail per step with file:line for each finding. Do not redesign a screen that passes.
