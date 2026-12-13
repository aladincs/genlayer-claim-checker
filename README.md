# ClaimChecker — GenLayer Intelligent Contract

Check whether a public web page supports a claim, decided by AI validators
on GenLayer.

## Deployed

- **Network:** GenLayer Studio (Studionet)
- **Contract:** `0x4a302de2705aE52416a23089B70e16954f01F374`
- **Explorer:** https://explorer-studio.genlayer.com/address/0x4a302de2705aE52416a23089B70e16954f01F374
- **Deploy tx:** `0x2000b1ec2f22e71b0b3dfc2ae63b2b94414970ee6a07d9488fc40aa5acfa7210` (ACCEPTED / SUCCESS, 2026-12-13)

## How it works

- `check_claim(claim, evidence_url)` — validators fetch the page, an LLM
  returns one label (`supported` / `unsupported` / `unclear`), and the
  validator function independently re-runs the same judgment and only
  agrees on the same label. Only the label is stored on-chain, so
  consensus is over a small, well-defined value.
- `get_verdict(id)` / `get_count()` — read stored verdicts.

Design notes: page content is treated as untrusted data (prompt-injection
guard in the prompt), inputs are length-capped, evidence must be https,
and the leader result is validated against the allowed label set before
consensus.

## Test

Local logic test (mocked `genlayer` module, not GenVM):

```sh
python3 tests/test_local_mock.py
```

## Deploy

1. Open https://studio.genlayer.com, paste `contracts/claim_checker.py`.
2. Deploy on Studionet, call `check_claim` with a sample claim + URL.
