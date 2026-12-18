# Tensor Common

## Installation

```sh
npm i @tensor-hq/tensor-common
yarn add @tensor-hq/tensor-common
```

## Development

You need Node.js 22.13 or newer and pnpm 11.

```sh
pnpm install
pnpm build
pnpm test
```

Each folder in `packages/` is a separate package with its own lockfile. Run `pnpm install` and `pnpm build` there as well, and `pnpm test` in `packages/solana-v1-contrib`, the only one with tests.
