# react-uikit
<a id="readme-top"></a>

[README.md template](https://github.com/ArickCodeGuy/readme-template)

React 19 UI kit with dark and light themes: buttons, inputs, selects, tables, modals, alerts,
tooltips and more. Every component is prefixed with `K` (`KButton`, `KTable`…), is typed, has
Storybook stories and is covered by visual screenshot tests in both themes. Icons are
[Font Awesome Free](https://fontawesome.com/icons) solid icons.

Used by [Repeater](https://github.com/ArickCodeGuy/repeater)
([live app](https://arickcodeguy.github.io/repeater/)).

| Dark (default)                                                                                               | Light                                                                                                         |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| ![KTable, dark](src/components/KTable/__snapshots__/KTable.visual.test.tsx-snapshots/KTable-WithActions-dark-linux.png) | ![KTable, light](src/components/KTable/__snapshots__/KTable.visual.test.tsx-snapshots/KTable-WithActions-light-linux.png) |

## Table of Contents

- [Getting started](#getting-started)
- [Versions](#versions)
- [Contributing](#contributing)
- [Style guide](#style-guide)
- [Tests](#tests)
- [Optional](#optional)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## Getting started

### Develop the kit

```cmd
pnpm i
pnpm dev
```

`pnpm dev` opens Storybook at `http://localhost:7007` with every component, its props and a
theme switcher in the toolbar.

| Script                              | What it does                                                   |
| ----------------------------------- | -------------------------------------------------------------- |
| `pnpm dev`                          | Storybook on port 7007                                         |
| `pnpm build`                        | Type check, then build `dist/` (ESM, `index.css`, bundled `index.d.ts`) |
| `pnpm build-pack`                   | `build` + `npm pack`: creates `react-uikit-<version>.tgz`      |
| `pnpm lint`                         | ESLint                                                         |
| `pnpm icons`                        | Regenerates `KIconNames` from the installed Font Awesome       |
| `pnpm playwright`                   | Visual screenshot tests, see [Tests](#tests)                   |
| `pnpm build-storybook`              | Static Storybook in `storybook-static/`                        |

### Use it in an app

The package is not published to npm. Build a tarball and install it from a file:

```cmd
pnpm build-pack
```

Copy `react-uikit-<version>.tgz` next to the app and add it to the app's `package.json`:

```json
{
  "dependencies": {
    "react-uikit": "file:../react-uikit-1.0.8.tgz"
  }
}
```

Import the styles once, at the app's entry point, then use the components:

```tsx
// main.tsx
import 'react-uikit/styles';
```

```tsx
import { useState } from 'react';
import { KButton, KModal } from 'react-uikit';

export function DeleteButton({ onDelete }: { onDelete: () => void }) {
  const [is_shown, setIsShown] = useState(false);
  return (
    <>
      <KButton iconLeft="trash" presetStyle="SECONDARY" onClick={() => setIsShown(true)}>
        Delete
      </KButton>
      <KModal isShown={is_shown} close={() => setIsShown(false)}>
        <KButton autoFocus onClick={onDelete}>Yes, delete</KButton>
      </KModal>
    </>
  );
}
```

- **TypeScript**: types ship with the package. CSS has no type declarations, so add
  `declare module 'react-uikit/styles';` to the app's `vite-env.d.ts`.
- **Themes**: dark by default; `document.body.classList.add('light')` switches to light.
  Set `document.documentElement.style.colorScheme` too, so native controls and scrollbars follow.
- **SCSS variables** (breakpoints, block colors, gaps): `@use 'react-uikit/vars' as *;`
- **Peer dependencies**: `react` and `react-dom` ^19.2. Font Awesome is a dependency: its CSS
  is imported by the kit, and the app's bundler emits the solid font as its own file.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Versions

That would include dependencies that are not tracked in `package.json` or can not be directly tracked.

- Node - 20.19+ or 22.12+ (required by Vite 7)
- pnpm - any recent version (`pnpm-lock.yaml`)
- Playwright browsers - Chromium, for the visual and Storybook tests:
  `pnpm exec playwright install chromium`

The kit's own version is in `package.json`; every version's changes are in [CHANGELOG.md](CHANGELOG.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

- Package manager: `pnpm`
- Formatting: single quotes, 2 spaces
- Linting: `pnpm lint` (ESLint with the React hooks, React refresh and Storybook plugins)
- Every change goes into [CHANGELOG.md](CHANGELOG.md) under a new version, and
  `version` in `package.json` is bumped to match
- A changed look needs updated screenshots: `pnpm playwright:update-snapshots`, then check the
  new images in the diff before committing them

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Style guide

`typescript` + `scss`:

- **File structure**: one folder per component in `src/components/`:

  ```
  KButton/
    KButton.tsx       component
    types.ts          props and other types (KButtonProps…)
    constants.ts      constants, if any
    styles.scss       component styles
    index.ts          public exports
    components/       sub-components (KButtonIcon)
    utils/            helpers used only by this component
    __stories__/      KButton.stories.tsx
    __tests__/        KButton.visual.test.tsx, helpers.tsx
    __snapshots__/    screenshots, generated
  ```

  Every component is exported from `src/components/index.ts`; shared helpers live in
  `src/utils/` (`classNameArrayToString`, `trim`, `sleep`, `ActionQueue`, `AnimationApplier`)
  and global styles in `src/assets/styles/`.
- **Naming**: components and their folders `K` + `PascalCase` (`KInputFile`), props types
  `<Component>Props`, string unions for variants in `UPPER_CASE` (`size: 'DEFAULT' | 'MINI'`,
  `presetStyle: 'SECONDARY'`)
- **CSS classes**: the root element gets the component name (`.KButton`), parts are prefixed
  with it (`.KTable-row`); colors come from CSS variables (`--bgc`…) so both themes work
- **Types**: `type` aliases, generic where the data varies (`KTableProps<K>`, `KSelectProps<T>`)
- **Functions**: function components and hooks; plain props, controlled state where the parent
  owns it (`isShown` + `close` in `KModal`)
- **Comments**: JSDoc on props (`/** Default \`SUCCESS\` */`): Storybook and the editor show them

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Tests

**Visual tests** (Playwright component testing): every component renders its stories and
compares a screenshot with the committed one in `__snapshots__/`, once per theme.

```cmd
pnpm playwright                      # both themes
pnpm playwright:dark                 # one theme
pnpm playwright:update-snapshots     # accept the new look
```

Missing screenshots are created on the first run. They are rendered on Linux (the `-linux`
suffix); fonts render slightly differently on other systems, so compare there for exact matches.

**Storybook tests** (Vitest + `@storybook/addon-vitest`): every story is rendered in headless
Chromium, failing on render errors and play-function assertions. Run them from Storybook's
testing panel or with `pnpm exec vitest --project=storybook`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Optional

### Components

| Component                | What it is                                                                          |
| ------------------------ | ----------------------------------------------------------------------------------- |
| `KButton`                | Button with left/right icons, `DEFAULT`/`MINI` sizes and preset styles              |
| `KIcon`                  | Font Awesome solid icon by name (`KIconNames`), with size                           |
| `KInput`                 | Text field with label                                                               |
| `KTextarea`              | Multi-line field, optional `autoResize` up to `maxRows`                             |
| `KInputColor`            | Color picker field                                                                  |
| `KInputFile`             | File picker field                                                                   |
| `KCheckbox`              | Checkbox with optional label                                                        |
| `KSelect`                | Dropdown select with typed options                                                  |
| `KTable`                 | Table with sorting, pagination, row actions, row selection and actions on selected rows |
| `KModal`                 | Modal closed by its button, a background click or `Escape`; focuses `autoFocus` elements |
| `KAlert`                 | Success, warning or error message; `onClose` adds a close button                    |
| `KTooltip`               | Tooltip on hover, keyboard focus and tap; flips when it doesn't fit                 |
| `KAccordion`             | Expandable section                                                                  |
| `KCard`                  | Card with image (and fallback), title, link and actions; `KCardSceleton` while loading |
| `KTitle`                 | Heading with actions                                                                |
| `KList`                  | Renders a list of items with a given component                                      |
| `KNestedListDragAndDrop` | Nested list reordered by drag and drop                                              |
| `KSceleton`              | Loading placeholder                                                                 |

Global styles also provide a grid (`.krow`, `.kcol`), layout helpers (`.container`, `.section`,
`.flex-box`) and themed headings, links and scrollbars.

### Build

`vite build` in library mode: ESM only (`dist/index.js`), styles in `dist/index.css`, types
bundled into `dist/index.d.ts` by `vite-plugin-dts`. `react`, `react-dom`,
`react/jsx-runtime` and Font Awesome stay external, so the app bundles them once. The
package contains only `dist/` and `src/assets/styles/_vars.scss`.

### Contact

[@ArickCodeGuy](https://github.com/ArickCodeGuy)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

[ArickCodeGuy/readme-template](https://github.com/ArickCodeGuy/readme-template) for this README's structure  
[Font Awesome Free](https://fontawesome.com/) icons  
Initially copied a lot of config files and dependencies from [gravity-ui/uikit](https://github.com/gravity-ui/uikit)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

No license yet: the repository has no `LICENSE` file.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
