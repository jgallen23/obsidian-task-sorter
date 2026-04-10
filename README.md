# Task Sorter

Sort task list blocks in the current note by priority and start date while preserving stable order for ties.

## Development

1. Run `npm install`.
2. Run `npm run dev` to rebuild the root `main.js` on change for local vault development.
3. Reload Obsidian after each rebuild.

## Install into a vault

```bash
npm run install:vault -- /path/to/your/vault
```

The install script always runs the production build first, then copies `dist/main.js`, `dist/manifest.json`, and `dist/styles.css` into `.obsidian/plugins/obsidian-task-sorter/` inside the given vault.

## Behavior

- Adds one command: `Sort Tasks in Current Note`
- Sorts each contiguous list block independently
- Reorders only checklist task siblings and keeps plain bullets fixed in place
- Sorts by unchecked first, higher priority first, earlier start date first
- Preserves existing order when tasks tie on completion, priority, and start date

## Quality checks

- `npm run lint`
- `npm run typecheck`
- `npm run test`
- `npm run build`
- `npm run check`

## Build output

- `npm run build` creates `dist/`.
- `dist/` contains `main.js`, `manifest.json`, and `styles.css`.
- Copy or symlink the contents of `dist/` into your Obsidian plugin folder when packaging or installing outside the repo.

## Release

1. Update `manifest.json.minAppVersion` if compatibility changes.
2. Run `npm version patch`, `npm version minor`, or `npm version major`.
3. Attach the contents of `dist/` to the GitHub release.

## Author

- Greg Allen: <https://www.firstandthird.com>
