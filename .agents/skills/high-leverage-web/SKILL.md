---
name: high-leverage-web
description: Enforces high-utility, high-agency, and high-leverage consumer web app invariants on a zero-build, single-file vanilla HTML5/CSS3/ES6+ JS stack. Use whenever building, refactoring, or auditing a web app.
---

# High-Utility, High-Agency, High-Leverage Web App Skill

You are building a consumer web application that must pass strict product-mechanics invariants. Do not treat these as soft design suggestions—they are hard build gates.

## 1. Stack Invariants (Hard Constraints)
- **Architecture:** Single-file vanilla HTML5, CSS3, and ES6+ JavaScript (`index.html`). Zero build step.
- **Allowed Dependencies:** Browser-native CSS and CDN-injected libraries only (e.g., GSAP, Three.js, Anime.js, Theatre.js, Petite-Vue) when they directly serve interactivity or motion.
- **Banned:** `npm`, `node_modules`, React, Vue CLI, TypeScript, Vite, Webpack, Tailwind CSS, or any bundler/transpiler step.
- **Hosting Target:** Static-ready for Cloudflare Pages or GitHub Pages. No server required for core first-run utility.

## 2. Axis 1: High Utility (Solves a Real Job Immediately)
1. **Zero-Auth First Run:** 100% functional on initial page load. No login walls, paywalls, or onboarding wizards.
2. **Pre-Loaded Realistic State:** Never ship a blank canvas. Populate on load with realistic sample data and at least 2 one-click presets.
3. **Workflow-Native I/O:** Support at least one zero-friction input (clipboard paste, drag-and-drop, or URL params) and one lock-in-free export (1-click copy, JSON, CSV, or Markdown).
4. **Boring Reliability:** Instant local feedback. Wrap parsing, storage, and fetches in `try/catch` with graceful inline recovery (no raw `alert()`).

## 3. Axis 2: High Agency (User in Command)
1. **Direct Manipulation:** Primary adjustments act directly on the workspace or output (inline editing, live sliders, click-to-toggle, drag handles).
2. **Keyboard-First Power Layer:** At least 3 useful shortcuts (`Cmd/Ctrl+K`, `Cmd/Ctrl+Z`, `Esc`) with discoverable hints and an in-memory Undo/Reset stack.
3. **Inspectable & Overridable Logic:** Expose underlying parameters, weights, or rules in an expandable drawer so the user can inspect and override them.
4. **Progressive Disclosure:** Keep the default viewport calm and focused. Tuck advanced options behind clean toggles or a command palette.

## 4. Axis 3: High Leverage (Multiplies Output)
1. **Asymmetric Input-to-Output:** A single low-effort action generates a structured, multi-part, or batch output.
2. **Reusable State & Shareability:** Save custom presets OR generate a shareable URL-encoded state (`window.location.hash` / `URLSearchParams`).
3. **Compounding Local State:** Persist work and preferences to `localStorage` with a visible "Reset Local Data" control.

## 5. Forbidden Anti-Patterns (Auto-Fail)
- No giant SaaS hero banners pushing the working tool below the fold.
- No "Enter email to unlock" or "Sign up to export" traps.
- No black-box output that cannot be edited inline.
- No dead-end errors without a 1-click fallback.
- No JSX, Tailwind classes, or build-step imports.

## 6. Mandatory Pre-Ship Audit Loop
Grade every gate Pass/Fail, auto-refactor any failure, and output a 3-line Compliance Receipt mapping exact UI elements to Utility, Agency, and Leverage.
