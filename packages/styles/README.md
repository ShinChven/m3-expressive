# Material 3 Expressive Styles

Framework-agnostic Material 3 Expressive CSS tokens, color schemes, spring transitions, and component styles.

## Copy Into Your Project

```bash
node .agents/skills/m3-expressive/scripts/copy-m3.mjs --target ./src/styles/m3 --framework css
npm install @fontsource-variable/roboto-flex material-symbols
```

## Usage

```css
/* In your CSS entry point */
@import "./styles/m3/index.css";
@import "./styles/m3/fonts.css";
```

Or in JS/TS:

```js
import '@/m3/styles/index.css'
import '@/m3/styles/fonts.css'
```
