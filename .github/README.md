# midnight-wallet for UmbraDB

The official [midnight-wallet](https://github.com/midnightntwrk/midnight-wallet) plus one package, `umbradb-sync`, which
syncs a wallet from an [UmbraDB](https://github.com/midnightntwrk/umbradb) server instead of a midnight-indexer. This
repository holds the source and releases that package, nothing else.

It follows Midnight's [support matrix](https://docs.midnight.network/relnotes/support-matrix), which lists **Wallet SDK
2.0.1**.

## Install

```bash
npm install @midnightntwrk/wallet-sdk@2.0.1 https://github.com/midnight-experiments/midnight-wallet/releases/download/umbradb-sync-0.0.3/midnightntwrk-wallet-sdk-umbradb-sync-0.0.3.tgz
```

Every other wallet package comes from npm, unchanged. How to connect, save a wallet and set the options:
[the package's README](../packages/umbradb-sync/README.md). Two complete programs, one for the terminal and one web
page: [umbra-midnight-wallet-poc](https://github.com/midnight-experiments/umbra-midnight-wallet-poc).

## What differs from the official repository

- **Added:** [`packages/umbradb-sync`](../packages/umbradb-sync), its entries in `yarn.lock`, and a changeset.
- **Replaced:** `.github`, which holds this file and the release workflow.
- **Unchanged:** everything else, at the official tag `@midnightntwrk/wallet-sdk@2.0.1`, which is commit `304fd591`.
  `git diff 304fd591 main` shows the difference.

## Release

1. Raise `version` in `packages/umbradb-sync/package.json`, `WRITTEN_BY` in
   `packages/umbradb-sync/src/wiring/save/envelope.ts`, and the links above and in the package's README. Merge it into
   `main`.
2. Push a tag with that version:

   ```bash
   git tag umbradb-sync-0.0.4 && git push origin umbradb-sync-0.0.4
   ```

GitHub then tests, builds and publishes the file. Never replace a published file: projects check its hash.

## The next Wallet SDK version

When the support matrix lists another version:

1. On a branch, replace every official file with the one of that version's official tag, and write `yarn.lock` anew with
   `yarn install`. Do not merge the tag: `main` went back from later code to 2.0.1, so a merge would leave changes out.
2. Make the package fit: build, typecheck and unit tests.
3. Set the version in the release workflow (`WALLET_SDK`) and in both READMEs, then merge into `main` and release.
