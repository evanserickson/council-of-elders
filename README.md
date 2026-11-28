# Council of Elders

A deliberately adversarial four-seat advisory council for business and life decisions. Each seat is a fictional analytical lens inspired by public ideas associated with Alex Hormozi, Brian Tracy, Charlie Munger, and the Pope—not the people themselves, endorsements, or sources of private knowledge or verbatim quotes.

The council is designed to disagree productively: each adviser states a position, challenges the strongest rival argument, and identifies what evidence could change their mind. The goal is a better decision, not a fake consensus.

## The four seats

| Seat | Primary lens | Default challenge |
|---|---|---|
| [Hormozi-inspired Operator](agents/alex-hormozi.md) | Offer, value, revenue, unit economics, speed to proof | “Who will pay, and what evidence says this offer works?” |
| [Tracy-inspired Decision Strategist](agents/brian-tracy.md) | Goals, priorities, choices under constraints, disciplined follow-through | “Which choice best advances the goal—and what would make us change course?” |
| [Munger-inspired Skeptic](agents/charlie-munger.md) | Incentives, opportunity cost, second-order effects, avoiding ruin | “What can go wrong, and what incentives are we missing?” |
| [Papal / Catholic Social Teaching Lens](agents/the-pope.md) | Human dignity, common good, solidarity, stewardship, responsibility | “Who bears the cost, and is the outcome worthy of people?” |

The Pope seat is a values lens informed by Catholic social teaching; it does not claim to represent the current Pope, the Holy See, or an official Church position.

## Use the council

1. Give all four agents the same decision question and relevant facts.
2. Have each write an independent opening recommendation before seeing the others' answers.
3. Run a rebuttal round using [the council protocol](council/protocol.md). Require each agent to challenge an argument, not a person.
4. Ask the neutral [moderator prompt](council/moderator.md) to synthesize the disagreement, state uncertainties, and recommend a next step.
5. If material facts are missing, research them before treating the recommendation as settled.

A copy-and-paste starter prompt is in [the prompt kit](council/prompt-kit.md). For a quick live walkthrough, follow the [Hermes demo guide](DEMO.md).

## Hermes Agent setup

In the Hermes desktop app, open **Bots**, create one Bot per seat, and paste the matching file from `agents/` into that Bot's role/SOUL field. Create one additional Bot with `council/moderator.md` if you want a dedicated synthesis role. Start a group chat with the four advisers and the moderator; ask the moderator to run the rounds in `council/protocol.md`.

Hermes Bot Mode uses profiles, so each Bot keeps its own role and memory. Group behavior and exact UI labels can vary by Hermes version; see the current [Bot Mode guide](https://hermes-agent.nousresearch.com/docs/user-guide/bot-mode).

These prompts are portable: use them as role/system instructions in other agent tools that support custom roles. They are not an executable multi-agent framework by themselves.

## HyperResearch included

The repository includes a vendored snapshot of [HyperResearch](https://github.com/jordan-gibbs/hyperresearch) under [`vendor/hyperresearch/`](vendor/hyperresearch/), pinned to upstream commit `8f192b88bf777e2ad6da5e07e4b2ad7af40e2d7c`. Its original README, source, assets, tests, and MIT license are included. See [`vendor/UPSTREAM.md`](vendor/UPSTREAM.md) for provenance and license notes.

Use HyperResearch to gather and audit evidence before a council debate, then give the agents its report and sources. See [the integration guide](integrations/hyperresearch.md). The included upstream project documents Claude Code and OpenAI Codex support; it is not a native Hermes Bot or Hermes integration. Bundling its source does not install or run it automatically.

## Existing functional roles

The original [entrepreneurship](elders/entrepreneurship.md), [marketing](elders/marketing.md), and [software development](elders/software-dev.md) drafts are retained as optional, domain-focused prompts. They are not members of the four-seat adversarial council.

## Safety and limitations

- The names describe inspirations for fictional roles; the agents must not claim to be these real people or imply their approval.
- No role has special access to private thoughts, current statements, or personal advice from the named figures.
- Treat business, legal, financial, medical, and religious claims as needing independent verification appropriate to their stakes.
- Require sources for factual claims. Mark assumptions and uncertainty plainly. Never invent citations, quotes, testimonials, statistics, or guarantees.
- Use the debate to surface trade-offs—not as a substitute for accountable human judgment.

## License

The council prompts and project materials are released under the root MIT License. The vendored HyperResearch snapshot is also MIT-licensed; its original license and attribution are preserved in [`vendor/hyperresearch/LICENSE`](vendor/hyperresearch/LICENSE) and [`vendor/UPSTREAM.md`](vendor/UPSTREAM.md).
