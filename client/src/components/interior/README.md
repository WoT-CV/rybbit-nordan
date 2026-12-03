# Ported micro-interactions

Components and hooks adapted from interior.dev and Beautiful UI under the MIT license. See [Third-party licenses](THIRD_PARTY_LICENSES.md).

- **Rendering.** Reuse the hook, state machine, timings and accessibility behavior. Render through Rybbit primitives (`Button`, Radix, `cn()`) and follow the [design tokens](../../../../DESIGN.md) for neutral surfaces, emerald accents, radii up to 4.8 px and flat resting states.
- **Motion.** Import from `"framer-motion"` and reuse the springs, easings and fades in [the motion helpers](../../lib/motion.ts). Keep the DOM structure stable when the reduced-motion preference changes. `<MotionConfig reducedMotion="user">` handles Framer Motion animations.
- **Keep Radix for overlays** (dialogs, popovers, menus, tooltips). Borrow upstream spring values, not the components.
- **Localize every string**, including aria-labels and sr-only announcements, with `useExtracted()`, and format numbers for the active locale.
- **Header comment** on the first line of each ported file: `// Adapted from interior.dev "<Component>" (MIT). See ./THIRD_PARTY_LICENSES.md` (or `Beautiful UI "<Component>"`).
- **Never install with the shadcn CLI.** Registry items declare the `motion` package, which would add a second copy of framer-motion.
