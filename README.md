# VueForge

**Status: Archived.** VueForge is the former CodeMonster Vue component library. Its successor,
[CodeMonster UI](https://github.com/codemonster-ru/ui), supports Vue 3 and server-rendered HTML
with shared styles and design tokens.

Existing applications may continue to install and use these packages under their existing
versions. No new features, no new components, no new platform support will be added here. Security
fixes are evaluated case by case; feature requests and non-critical bugs will not be worked.

## New projects

Use [`@codemonster-ru/ui-vue`](https://github.com/codemonster-ru/ui) for Vue 3. The
[migration guide](https://github.com/codemonster-ru/ui/blob/main/docs/migrate-from-vueforge.md)
shows where to find replacement components, layouts, and developer tools. The Composer adapter
for Annabel Razor is available from [CodeMonster UI for Annabel Razor](https://github.com/codemonster-ru/ui-razor).

## Packages

| Package | What it was |
| --- | --- |
| `@codemonster-ru/vueforge-core` | The Vue component library |
| `@codemonster-ru/vueforge-layouts` | Page layouts (`AdminLayout`, `AppShell`, `DocumentLayout`, and others) |
| `@codemonster-ru/vueforge-icons` | Icon rendering: 116 icons, two families, four variants |
| `@codemonster-ru/vueforge-theme` | Design tokens and theme switching |
| `@codemonster-ru/vueforge-codeblock` | Syntax-highlighted code blocks, via Shiki |
| `@codemonster-ru/vueforge-playground` | Interactive code editor and live preview UI |
| `@codemonster-ru/vueforge-playground-core` | The TypeScript worker and sandboxed iframe runtime behind Playground |
| `@codemonster-ru/vueforge-playground-vite-plugin` | A Vite plugin turning demo files into virtual modules for Playground |

## History

This repository was extracted from [`codemonster-ru/ui`](https://github.com/codemonster-ru/ui) on
2026-09-03, preserving each package's commit history via `git subtree split`. Two packages
(`vueforge-layouts`, `vueforge-icons`) were renamed shortly before the extraction to free their
names for CodeMonster UI's own packages; their history here starts at the rename, and their fuller
history remains in `codemonster-ru/ui`'s own git log.

## Support

See [contributing](./CONTRIBUTING.md) for the active successor repositories.
Report suspected vulnerabilities through the [security policy](./SECURITY.md).

Licensed under the [MIT License](LICENSE).
