# datavendor 0.12.0

Prepare a private upload for DataVendor evaluation and verify delivery on DataVendor.

This marketplace is public. Restart the client after installing or upgrading, then sign in to `https://api.datavendor.ai/v2/mcp` when it asks.

## Claude Code

Install:

```sh
claude plugin marketplace add hud-evals/datavendor-plugins && claude plugin install datavendor@dv-vendor-prod
```

Upgrade:

```sh
claude plugin marketplace update dv-vendor-prod && claude plugin update datavendor@dv-vendor-prod
```

Remove:

```sh
claude plugin uninstall datavendor@dv-vendor-prod && claude plugin marketplace remove dv-vendor-prod
```

## Codex

Install:

```sh
codex plugin marketplace add hud-evals/datavendor-plugins && codex plugin add datavendor@dv-vendor-prod
```

Upgrade:

```sh
codex plugin marketplace upgrade dv-vendor-prod
```

Remove:

```sh
codex plugin remove datavendor@dv-vendor-prod && codex plugin marketplace remove dv-vendor-prod
```

Install the matching dv CLI separately. Check the team and environment before confirming an upload. Use only approved test data. Do not create or change a listing.

[Privacy](https://www.hud.ai/privacy-policy)
