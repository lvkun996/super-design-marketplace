---
name: super-ios-glass-tabbar
description: Design or refine floating mobile tab bars with a translucent iOS glass capsule, clear active state, and consistent icons. Use for tab-bar UI implementation or visual polish; not for unrelated navigation systems.
---


# Super iOS Glass Tab Bar

Use this skill to refine floating mobile bottom navigation with a translucent rail, horizontal capsules for press and selection, and outline icons with optional visible labels.

## Design and behavior

- Use equal-width slots inside one fully rounded, translucent rail. Respect bottom and side safe areas. Reserve enough space beneath scrollable content to expose its last item above the bar.
- Keep both highlights visibly wider than tall, especially with five tabs. Start with the slot width minus 4px, then use `aspect-ratio: 1.38` and cap the height at rail height minus 8px. A fixed rail-relative highlight height becomes nearly circular as the slots narrow. Center each capsule vertically and keep it within its slot.
- On pointer-down over an unselected tab, show a shallow gray capsule behind its contents. Use `:active` or equivalent press state so it disappears on release or cancellation. Mark selection with a brighter translucent white capsule and use the same near-black icon and label color in both states on a light rail. Pressing the already-selected tab can use a slight scale for feedback without drawing a second capsule over it.
- Keep one moving selection indicator below the tab contents, with `pointer-events: none` in an isolated stacking context. Measure the selected slot width and offset, center and clamp the indicator within the rail, and recompute on route changes and resize. Enable the position and width transitions after initial measurement. The pressed capsule can use a tab pseudo-element inset 2px on either side, behind the content.
- Preserve navigation semantics, routes, accessible names, and the icon family. Use the same outline glyph in both states and inherit `currentColor`. For recognizable destinations, try a vertically centered 34px icon with its label visually hidden and available to assistive technology. Use a 25px icon with a visible 11px label when the destination needs text. Verify the 34px icon fits the narrowest supported five-tab rail. If a halo appears, inspect the glyph, pseudo-elements, filters, shadows and stacking order before changing colors.
- Give the rail an opaque fallback where backdrop filters are unsupported. Honor reduced transparency with an opaque neutral rail, white selection and a distinct pale gray press state. Honor reduced motion by disabling the indicator slide and press transitions.
- Check the actual rendered press and selected states on both white and lightly tinted content. Verify all destinations, a narrow five-tab layout, safe-area spacing, and content clearance. Distinguish browser simulation from device verification.

## Liquid glass selection motion

Use this variant when the brief calls for the moving lens from Hardik Gondhiya's Figma Riff “UI Liquid Glass Menu” or for a similar refractive tab transition. The same translucent lens glides between fixed icons. As its curved edge crosses an icon, the covered strokes visibly bend and spread outward, with a narrow warm and cyan fringe at the rim. The icon is crisp again when the lens settles.

- Animate the existing selection capsule from its current rendered position to the new selected slot. For visible refraction, start with 450ms and `cubic-bezier(.333333, 0, .666667, 1)`. This gradually accelerates and decelerates, with the capsule halfway through its travel at half the duration. Tune the time spent crossing the glyph as well as the total duration. The base slide's front-loaded easing can cross most of a glyph early even at a longer duration. If the user selects another tab mid-flight, retarget from the current position and cancel the previous optical transition. Update navigation and active semantics immediately.
- Keep the capsule fill behind the contents. For the optical pass, use a decorative layer clipped to the moving capsule and registered to the fixed icon coordinates. Use distance to the curved capsule boundary to remap the underlying icon samples along the local surface normal. Increase displacement nonlinearly toward the rim so the crossing stroke fans outward while its inner segment stays connected and sharp. Sample red, green and blue at slightly different distances to produce warm and cyan fringes at peak curvature. Use only enough smoothing for antialiasing. Inspect a mid-crossing frame with a cornered outline such as a cube: its near face stays recognizable and its far edges curve and widen into the lens boundary. Ramp the optical effect down to zero as the lens settles. Keep labels and the rest of each icon crisp. If using a duplicate icon layer, make it non-interactive and hidden from assistive technology, and mask the original where the refracted copy replaces it to prevent doubled strokes.
- For a 25px outline icon, try an inner rim band about 8–12px wide and 4–6px of peak sample displacement at the rim. The five-tab preview used a 9px band with peak red, green, and blue offsets of 5.6px, 4.7px, and 3.7px. Compare at the same displacement when moving to 34px icons, then tune the effect at normal speed on the target platform. Use the current rendered lens geometry for the optical pass. Time the strength around actual rim–glyph overlap, especially on adjacent switches where the optical layer can cross a glyph early or late in the slide.
- Use the ordinary capsule slide when localized refraction is unavailable or reduced transparency is requested. With reduced motion, place the capsule at the destination immediately and omit the optical pass.
- Check adjacent and non-adjacent switches in both directions, fast taps during a transition, and the settled state. At normal speed, look for the outline to visibly bend and spread as the rim crosses it. Scrub to the crossing frame and compare the shape with the original glyph. The crossing strokes should curve while the uncovered strokes stay sharp. Check that the deformation and fringe disappear at rest, with no doubled glyph, persistent halo, or clipped highlight at either end of a narrow five-tab rail.

## Reference values

These starting values combine the online-excel five-tab design with the liquid-glass refinements checked in the local Chrome preview. Adapt them to the product and the user's reference.

| Part | Reference |
| --- | --- |
| Rail geometry | 60px tall, 3px inner padding, 999px radius, width `min(480px, calc(100% - 20px - var(--safe-left) - var(--safe-right)))` |
| Rail surface | `rgba(238, 238, 242, .36)` with `blur(12px) saturate(150%)`, a thin white edge and a restrained shadow |
| Capsule geometry | Slot width minus 4px, 1.38:1 width-to-height ratio, max height 52px on a 60px rail, fully rounded |
| Pressed / selected fill | `rgba(216, 216, 222, .65)` / `rgba(255, 255, 255, .88)`, with no extra blur, border or shadow |
| Icon and label color on light rails | `#1c1c1e` in both states |
| Icon-only layout | 34px centered outline icon with an accessible name |
| Labeled layout | 25px icon and 11px label, label weight 600, 3px gap |
| Base slide | 330ms, `cubic-bezier(.22, .78, .24, 1)` for position and width |
| Refractive slide | 450ms, `cubic-bezier(.333333, 0, .666667, 1)` for position and width |
| Bottom offset | `max(12px, calc(env(safe-area-inset-bottom, 0px) + 10px))` |
