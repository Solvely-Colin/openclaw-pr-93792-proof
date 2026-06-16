# OpenClaw PR #93792 Proof Artifacts

External proof artifacts for OpenClaw PR #93792.

These screenshots and text proof logs are kept outside the OpenClaw product repository so the PR can reference real behavior proof without committing one-off proof artifacts into the codebase.

## Images

- `images/before-permission-setup.png` - baseline proof showing Android incorrectly falling through to Permission Setup while node capability approval was still pending.
- `images/after-node-approval-pending.png` - after-fix proof showing Android stopping at Node Approval Pending after setup-code pairing.

## Logs

- `logs.md` - share-safe text proof log with commands, observed UI text, and sanitized gateway projection assertions.

## Source

Captured from the Android Studio-launched AVD `OpenClaw_FinalProof_API_36` during the PR proof run. Setup codes, tokens, raw API payloads, and private runtime state are not included in this artifact repo.
