# Material 3 Expressive for Vue 3

Material 3 Expressive components, design tokens and dynamic color theming for Vue 3.

## Copy Into Your Project

```bash
node .agents/skills/m3-expressive/scripts/copy-m3.mjs --target ./src/m3 --framework vue
npm install @material/material-color-utilities @fontsource-variable/roboto-flex material-symbols
```

## Usage

```vue
<script setup>
import '@/m3/styles/index.css'
import '@/m3/styles/fonts.css'
import { Button, useTheme } from '@/m3'

const { setSeed, setDark } = useTheme()
</script>

<template>
  <Button variant="filled" icon="add">Create</Button>
</template>
```

> All components are exported both directly (e.g. `Button`) and with the `M3` prefix (e.g. `M3Button`) for template flexibility.

## Components

- **Actions**: `Button`, `IconButton`, `ButtonGroup`, `SplitButton`, `Fab`
- **Communication**: `Badge`, `Icon`, `LoadingIndicator`, `LinearProgress`, `CircularProgress`
- **Containment**: `Card`, `CardActionArea`, `CardHeader`, `CardContent`, `CardActions`, `Divider`
- **Selection & Inputs**: `Switch`, `Checkbox`, `Radio`, `Slider`, `TextField`
- **Data**: `ListView` (virtualized list; standard, segmented; single and multiple selection)
- **Directives & Primitives**: `Ripple`, `v-ripple` directive
- **Composables**: `useTheme`
- **Core Utilities**: Re-exports all dynamic color, shape, and spring utilities from `./core`
