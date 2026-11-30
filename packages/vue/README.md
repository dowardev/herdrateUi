# @dowardev/herdrate-vue

Vue 3 component library with TUI/terminal aesthetic and Catppuccin theming.

35+ reusable components — typed props, auto-injected CSS, dark/light theme support.

## Installation

```bash
pnpm add @dowardev/herdrate-vue
```

or

```bash
npm install @dowardev/herdrate-vue
```

### Peer dependencies

- `vue` ^3.4.0

Optional (only needed for `CodeBlock` formatting):

- `prettier` ^3.0.0 (and language-specific plugins — see [formatter docs](https://herdrate.dowar.xyz/))

Both are marked as optional peer dependencies, so installing the library does
not pull them in. The language plugins (`prettier-plugin-sql`, `-java`, `-sh`,
`-toml`, `-rust`, `-csharp`, `@prettier/plugin-python`, `-ruby`, `-xml`) are
optional too: install only the ones your snippets need.

The package exposes a single entry point:

```json
{
  ".": {
    "types": "./dist/index.d.ts",
    "import": "./dist/herdrate-vue.es.js"
  }
}
```

Types and the ESM build ship together; the stylesheets are injected
automatically when any component is imported.

## Usage

CSS is automatically injected when importing any component — no manual imports needed.

```vue
<script setup lang="ts">
import { Button, Panel } from "@dowardev/herdrate-vue";
</script>

<template>
  <Panel divider>
    <template #header>Panel demo</template>
    <Button color="primary" @click="handleClick">Click me</Button>
    <template #footer>Panel footer</template>
  </Panel>
</template>
```

## Components

Accordion · Avatar · Badge · Box · Breadcrumbs · Button · ButtonGroup ·
Checkbox · CodeBlock · ComboBox · CommandPalette · Divider · Gutter · Input ·
Kbd · KbdGroup · KeyHint · LogLines · Menu · Modal · Panel · PanelBody ·
PanelFooter · PanelHeader · ProgressBar · Radio · ScrollView · Select ·
SearchBar · Spinner · StatusBar · Stepper · Table · Tab · TabPanel · Tabs ·
TabsList · Tag · TagInput · TipBox · Toast · ToastContainer · Todo · Toggle ·
Tooltip · TreeNode

## Composables

- `useToast()` — toast notifications
- `usePrettierFormatter()` — code formatting (lazy-loaded prettier)

## Design lines

The library ships two design lines, selected with the `design` prop:

- `tuix` — the default look: sharp corners, flat surfaces, monospaced accents.
- `rubik` — an alternate design with real form, animation and structure.

`design` is not a color scheme: it changes how the components are built. The
prop accepts `'tuix' | 'rubik'` and every component resolves its active line
in this order: the local `design` prop, the line injected by a provider
ancestor (for example `<Tabs>`), the nearest ancestor with a `data-design`
attribute, and finally the global line.

To switch the whole app at runtime:

```ts
import { setDesign } from "@dowardev/herdrate-vue";

setDesign("rubik"); // applies data-design on the document root
```

## Color system

9 semantic colors (`default`, `primary`, `info`, `success`, `warning`, `danger`,
`muted`, `accent`, `ghost`) with 3 fill modes (`solid`, `outline`, `ghost`).

Use the `Color` type and `DEFAULT_COLOR` constant:

```ts
import type { Color } from "@dowardev/herdrate-vue";
import { DEFAULT_COLOR } from "@dowardev/herdrate-vue";
```

## Documentation

Interactive docs and examples: <https://herdrate.dowar.xyz/>

## License

GPL-3.0-or-later — see [LICENSE](./LICENSE).

## Repository

- Source: <https://github.com/dowardev/herdrateUi>
- Issues: <https://github.com/dowardev/herdrateUi/issues>
- Documentation: <https://herdrate.dowar.xyz/>
