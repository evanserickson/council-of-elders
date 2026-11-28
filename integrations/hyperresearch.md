# HyperResearch integration

[HyperResearch](https://github.com/jordan-gibbs/hyperresearch) is a separate open-source deep-research project. This council repository links to it rather than copying or modifying its code.

## Recommended workflow

1. Read HyperResearch's current upstream README and confirm the supported platform, prerequisites, install command, and license: <https://github.com/jordan-gibbs/hyperresearch>.
2. Install and run it using the upstream instructions. The upstream project describes support for Claude Code and OpenAI Codex; do not assume the same pipeline runs natively inside Hermes Bot Mode.
3. Give it a focused, neutral research question. Ask it to surface competing evidence, source provenance, contradictions, and unanswered questions.
4. Review the report and citations yourself. Record the query, date, report path, and any important caveats in your project notes.
5. Provide the report and sources as shared context to all four council seats. Ask them to distinguish sourced facts from assumptions and to challenge unsupported conclusions.
6. Keep secrets, credentials, and confidential client material out of research prompts unless the tool and data terms have been reviewed for that use.

## What this integration does not do

- It does not bundle HyperResearch or automatically install it.
- It does not claim a native Hermes connector or Hermes Bot compatibility.
- It does not guarantee that a citation is accurate just because a research pipeline returned it. Verify important sources at their origin.

HyperResearch's features, requirements, and license can change. Use its upstream repository as the source of truth; the upstream project currently identifies itself as MIT-licensed.
