---
name: tactile-3d-workbench
description: Enforces museum-grade Dieter Rams x Teenage Engineering tactile hardware CSS, studio-lit beveled Three.js orthographic maquettes, and GSAP spring physics in zero-build single-file web apps.
---

# Tactile 3D Workbench Skill

## 1. Three.js Studio Maquette Rules (No Raw Boxes)
- **Renderer & Tone Mapping:** Set `renderer.toneMapping = THREE.ACESFilmicToneMapping`, `renderer.toneMappingExposure = 1.15`, `renderer.shadowMap.enabled = true`, `renderer.shadowMap.type = THREE.PCFSoftShadowMap`, and `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))`.
- **Studio Lighting:** Use a 3-point rig (warm directional key light casting soft shadows, cool rim light, soft hemisphere fill) plus a procedural studio environment map so `MeshPhysicalMaterial` catches subtle highlights instead of looking muddy.
- **Physical Baseplate & Contact Shadows:** Never float objects in an empty void. Place a matte ceramic drafting baseplate (`#EAE7DF`) with a subtle architectural grid and a `THREE.ShadowMaterial({ opacity: 0.14 })` plane underneath so every module casts crisp contact shadows.
- **Sculpted Hardware Geometry:** BANNED for primary subjects: raw sharp `BoxGeometry` blocks. Build recognizable industrial modules using beveled `ExtrudeGeometry`, `CylinderGeometry`, `CapsuleGeometry`, and smooth `TubeGeometry` fiber paths with glowing animated data-pulse spheres.
- **Materials:** Combine matte ceramic (`MeshPhysicalMaterial`, roughness `0.75–0.85`), brushed anodized aluminum (metalness `0.35`, roughness `0.4`), and frosted translucent glass (`transmission: 0.65`, `roughness: 0.15`, `thickness: 0.5`) for guardrail/firewall gates.
- **Camera, Pins & Motion:** Use `THREE.OrthographicCamera` at an isometric angle with damped pointer-parallax tilt + optional drag-to-orbit, HTML/CSS callout pins projected from 3D world coords (`vector.project(camera)`), and a GSAP **Explode View** that lifts modules with vertical guide-lines dropping to the baseplate.
- **Resilience:** Handle `ResizeObserver` cleanly and provide a crisp SVG/DOM fallback if WebGL is unavailable.

## 2. Machined Industrial Hardware CSS (Kill Generic SaaS Boxes)
- **Elevated Chassis Panels:** Warm daylight matte ceramic (`#F6F5F0` canvas, `#FCFBF8` cards) with a top-edge inner highlight (`inset 0 1px 0 rgba(255,255,255,0.85)`), hairline border (`rgba(26,26,26,0.10)`), and layered soft ambient shadows.
- **Recessed Instrument Wells:** Use darker warm stone (`#E5E2D9`) with `inset 0 2px 6px rgba(0,0,0,0.08)` for the 3D viewport bay, switchboard tray, and thermal printer slot.
- **Typography & Micro-Details:** Load `Inter` and `JetBrains Mono` from Google Fonts. Enforce `font-variant-numeric: tabular-nums` on all odometers, prices, and readiness scores. Add `10px` tracked uppercase monospace index labels (`FIG 01 // ...`, `letter-spacing: 0.12em`).

## 3. GSAP Tactile Hardware Controls & Pointer Micro-Tools
- **Rotary Dials:** Circular machined aluminum knob with radial tick marks, engraved indicator notch, active-detent LED dot, and GSAP spring overshoot (`back.out(1.7)`).
- **Rocker Switches:** Chunky two-tone toggles with concave shading, physical depression (`140ms–220ms`), and an adjacent status LED.
- **Aviation Safety Cover:** Translucent red-tinted ribbed flip-cover with top hinge pin (`rotateX(-115deg)`) protecting the recessed Panic Switch.
- **Thermal Printer Slot:** Slide generated artifacts out of a recessed slot with monospace receipt styling and perforated tear-off actions.
- **X-Ray Loupe:** Smooth 60fps CSS `clip-path: circle(...)` pointer-tracked inspection lens.
- **Motion Hygiene:** Honor `@media (prefers-reduced-motion: reduce)` while keeping all interactive states functional.

## 4. Visual Auto-Fail Gate
Fail and refactor before shipping if primary 3D subjects are un-beveled `BoxGeometry` floating without contact shadows, or if UI panels use flat generic `1px solid` SaaS borders.
