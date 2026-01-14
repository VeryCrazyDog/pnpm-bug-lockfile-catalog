This is a minimal reproducible repo to show that pnpm incorrectly removed the whole `catalogs` section in pnpm lockfile.

## Steps
1. Run `pnpm install` to install dependencies.
2. Change directory to `pacakges/bar`.
3. Run `pnpm remove react`. The whole `catalogs` section in pnpm lockfile is removed.
4. Restore all changed file, and run `pnpm --filter bar remove react`. `catalogs` section is not completely removed.
