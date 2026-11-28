# HyperResearch (included source)

The complete HyperResearch source snapshot is included at [`vendor/hyperresearch/`](../vendor/hyperresearch/). It is not a submodule and it is not installed or executed automatically.

- Upstream: <https://github.com/jordan-gibbs/hyperresearch>
- Pinned source commit: `8f192b88bf777e2ad6da5e07e4b2ad7af40e2d7c`
- The upstream MIT license is preserved at [`vendor/hyperresearch/LICENSE`](../vendor/hyperresearch/LICENSE).
- The original project README and docs in the vendored tree are the reference for setup and usage.

## Use it with the council

1. Review the bundled upstream [`README.md`](../vendor/hyperresearch/README.md) first. Check its current prerequisites and supported agent platforms; upstream documents Claude Code and OpenAI Codex, not native Hermes Bot support.
2. Install/run the included source following its upstream instructions. Because the code is bundled, it can be installed from `vendor/hyperresearch` instead of fetching the source separately, subject to the upstream project's current packaging requirements.
3. Use it to research a focused question. Keep secrets and confidential client information out of prompts unless the tools and data terms have been reviewed for that use.
4. Review the resulting citations and report. Pass the report and sources to all four council seats as shared context, and ask them to separate sourced facts from assumptions.
5. Use the council debate protocol at [`../council/protocol.md`](../council/protocol.md) to surface disagreement and unresolved evidence gaps.

## Updating the snapshot

This is a vendored snapshot, not a live link. To update it, compare a newer upstream release/commit, preserve its license and attribution, update the pinned commit in [`../vendor/UPSTREAM.md`](../vendor/UPSTREAM.md), and review changes before committing them.

Including the source does not guarantee research accuracy and does not make it a Hermes-native integration. Verify high-stakes claims at their original sources.
