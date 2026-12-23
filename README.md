# datavendor-staging 0.12.0

Prepare a private upload for DataVendor evaluation and verify delivery on DataVendor.

This marketplace is public. Restart the client after installing or upgrading, then sign in to `https://api.preprod.datavendor.ai/v2/mcp` when it asks.

## Claude Code

Install:

```sh
claude plugin marketplace add hud-evals/datavendor-plugins#staging && claude plugin install datavendor-staging@dv-vendor-staging
```

Upgrade:

```sh
claude plugin marketplace update dv-vendor-staging && claude plugin update datavendor-staging@dv-vendor-staging
```

Remove:

```sh
claude plugin uninstall datavendor-staging@dv-vendor-staging && claude plugin marketplace remove dv-vendor-staging
```

## Codex

Install:

```sh
codex plugin marketplace add hud-evals/datavendor-plugins --ref staging && codex plugin add datavendor-staging@dv-vendor-staging
```

Upgrade:

```sh
codex plugin marketplace upgrade dv-vendor-staging
```

Remove:

```sh
codex plugin remove datavendor-staging@dv-vendor-staging && codex plugin marketplace remove dv-vendor-staging
```

Install the matching dv CLI separately. Check the team and environment before confirming an upload. Use only approved test data. Do not create or change a listing.

[Privacy](https://www.hud.ai/privacy-policy)
