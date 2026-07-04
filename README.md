# TanStack Router Yarn PnP peer repro

This repository reproduces two package manifest issues from:

```sh
yarn dlx @tanstack/cli create --router-only --target-dir apps/repro --force --no-install --no-git --no-toolchain --no-examples --no-intent --package-manager yarn --framework React --yes
```

## Workspaces

- `apps/repro`: generated output from the TanStack CLI.
- `apps/fixed`: same generated app, with only package manifest fixes applied.

## Issues

### 1. Missing direct `@tanstack/router-core`

`apps/repro` installs `@tanstack/react-router-devtools`, which imports `@tanstack/router-devtools-core`.

`@tanstack/router-devtools-core` imports `@tanstack/router-core`, but the generated app does not provide `@tanstack/router-core` directly. Under Yarn PnP, this fails during Vite dependency optimization.

```sh
yarn dev:repro
```

Expected failure:

```txt
@tanstack/router-devtools-core tried to access @tanstack/router-core, but it isn't declared in its dependencies
```

![repro failure](docs/assets/repro-fails.png)

`apps/fixed` adds `@tanstack/router-core` to dependencies:

```sh
yarn dev:fixed
```

Expected result: Vite starts successfully.

![fixed app starts](docs/assets/fixed-starts.png)

### 2. Duplicate `@tanstack/router-plugin`

`apps/repro/package.json` contains `@tanstack/router-plugin` in both `dependencies` and `devDependencies`.

`apps/fixed/package.json` keeps `@tanstack/router-plugin` only in `devDependencies`.

## Verification

```sh
yarn install
yarn dev:repro
yarn dev:fixed
```

The repro app fails. The fixed app starts.
