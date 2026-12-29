---
name: tactile-3d-workbench
description: Enforces Dieter Rams x Teenage Engineering tactile hardware CSS, studio-lit beveled Three.js orthographic maquettes, and GSAP spring physics in zero-build single-file web apps.
---

# Tactile 3D Workbench Skill

## 1. Three.js Studio Maquette Rules (No Raw Boxes)
- **Renderer:** `ACESFilmicToneMapping` (exposure `1.15`), `PCFSoftShadowMap`, `devicePixelRatio` capped at `2`.
- **Lighting:** 3-point studio rig (warm directional key light casting soft shadows, cool rim light, hemisphere fill) + procedural studio environment reflection.
- **Baseplate:** Matte ceramic baseplate (`#EAE7DF`) with subtle grid + `THREE.ShadowMaterial({ opacity: 0.14 })` for real contact shadows.
- **Geometry:** BANNED: raw sharp `BoxGeometry` for primary subjects. Use beveled `ExtrudeGeometry`, `CylinderGeometry`, `CapsuleGeometry`, and `TubeGeometry` fiber paths with animated data-pulse spheres.
- **Materials:** Matte ceramic (`MeshPhysicalMaterial`, roughness `0.75-0.85`), brushed aluminum (`metalness: 0.35`, `roughness: 0.4`), and frosted glass (`transmission: 0.65`, `roughness: 0.15`) for guardrail gates.
- **Camera & Motion:** Orthographic isometric camera, damped pointer-parallax + drag-to-orbit, HTML callout pins via `vector.project(camera)`, and GSAP Explode View with vertical guide-lines. SVG fallback if WebGL fails.

## 2. Machined Industrial Hardware CSS
- **Elevated Panels:** Warm matte ceramic (`#F6F5F0` canvas, `#FCFBF8` cards), top highlight (`inset 0 1px 0 rgba(255,255,255,0.85)`), hairline border (`rgba(26,26,26,0.10)`), soft ambient shadows.
- **Recessed Wells:** Warm stone (`#E5E2D9`) with `inset 0 2px 6px rgba(0,0,0,0.08)` for 3D bay, switchboard, and thermal printer slot.
- **Typography:** Google Fonts `Inter` + `JetBrains Mono`, `font-variant-numeric: tabular-nums` on all odometers/prices, `10px` tracked uppercase index labels (`letter-spacing: 0.12em`).

## 3. GSAP Tactile Controls & Micro-Tools
- **Rotary Dials:** Machined knob with radial tick marks, active-detent LED, GSAP `back.out(1.7)` overshoot.
- **Rocker Switches:** Chunky two-tone toggles (`140ms-220ms`) with status LED.
- **Aviation Cover:** Translucent red ribbed flip-cover (`rotateX(-115deg)`) over Panic Switch.
- **Thermal Printer & X-Ray Loupe:** Monospace perforated receipt slide-out; 60fps CSS `clip-path: circle(...)` loupe. Honor `prefers-reduced-motion`.
