---
name: tactile-3d-workbench
description: Enforces Dieter Rams x Teenage Engineering tactile hardware interactivity, lightweight Three.js orthographic maquettes, and GSAP spring physics in zero-build single-file web apps.
---

# Tactile 3D Workbench Skill

## 1. Three.js Orthographic Maquette Rules
- **Camera & Lighting:** Use `THREE.OrthographicCamera` at an isometric angle with soft hemisphere + directional key light so models read like matte architectural ceramics, never dark sci-fi neon.
- **Geometry:** Build clean procedural primitives (rounded boxes, cylinders, glowing spline arcs) with matte `MeshStandardMaterial` (high roughness `0.75–0.9`, low metalness `0.05–0.15`).
- **Interactivity:** Implement raycasting for click-to-bounce inspection, a live "Explode View" vertical separation slider, and animated data-pulse particles along connecting arcs.
- **Resilience:** Handle `ResizeObserver` cleanly and provide a crisp SVG/DOM fallback if WebGL is unavailable.

## 2. GSAP Tactile Hardware Controls
- **Detented Rotary Dials:** Support pointer drag + click stepping with GSAP spring overshoot (`back.out(1.7)`).
- **Mechanical Rocker Switches:** Animate physical depression and shadow shift (`140ms–220ms`) with crisp state feedback.
- **Aviation Safety Cover:** Flip-up translucent cover over the Panic Switch requiring intentional lift before activation.
- **Thermal Printer Slot:** Slide generated artifacts out of a recessed slot with monospace receipt styling and perforated tear-off actions.

## 3. Pointer-Tracked Micro-Tools & Motion Hygiene
- **X-Ray Loupe:** Use CSS `clip-path: circle(...)` updated via pointer coordinates for smooth 60fps inspection over realistic document/UI artifacts.
- **Accessibility:** Honor `@media (prefers-reduced-motion: reduce)` by disabling springs/particles while keeping all interactive states functional.
