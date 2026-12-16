# Material 3 Expressive Core

Framework-agnostic Material 3 Expressive dynamic color calculations, spring motion physics, shape morphing, and DOM theme utilities.

## Copy Into Your Project

Copy `packages/core/src/` directly into your project (or run `copy-m3.mjs` for React/Vue setups) and install the color utility dependency:

```bash
npm install @material/material-color-utilities
```

## Features

- **Dynamic Color**: HCT color space scheme generators, tonal palettes, and CSS declarations.
- **Spring Motion**: Damped-spring solver, physics constants for spatial & effects springs, CSS `linear()` conversions.
- **Shapes & Morphing**: 35 Material shapes, SVG paths, polygon resampling, smooth outline morphing.
- **Theme Init Script**: Zero-flash inline theme loader for SSR.
- **Ripple DOM Engine**: Framework-agnostic ripple and state layer attachment.
