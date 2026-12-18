# Fumadocs

Adds a standalone Fumadocs documentation app to a pnpm workspace. The default destination and package name are `apps/docs` and `docs`. `--name handbook` creates `apps/handbook` with package name `handbook`.

The app includes MDX documentation pages, the Fumadocs search API, `llms.txt`, `llms-full.txt`, Markdown content routes, and generated Open Graph images. Its dependencies and scripts live in its own `package.json`; the block does not edit root scripts, catalogs, workspace files, CI, or another app.

This block requires a DeesseJS CLI release with the `workspaceApp` block output support from [deessejs/deessejs#767](https://github.com/deessejs/deessejs/pull/767). Until that CLI release, the descriptor is not consumable by the published CLI and this block is not published to the registry.

After the CLI support is released, add the official slug with:

```sh
deessejs block add fumadocs --dry-run
deessejs block add fumadocs --name handbook --yes --install
```

The app serves docs at `/docs`; naming the workspace app changes its directory and package name while leaving the documentation URL stable. Run `pnpm install` from the workspace root when the add command was used without `--install`, then use the app-local `dev`, `type-check`, `build`, and `start` scripts.

For deployment, create a Next.js project and set its root directory to `apps/docs` or the selected `apps/<name>` directory. The hosting platform should install from the pnpm workspace root so the workspace lockfile remains authoritative.
