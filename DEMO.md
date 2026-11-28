# Demo the Council in Hermes

This repository provides the role prompts; cloning it does not create Hermes Bot profiles automatically. Create the Bots once in Hermes Desktop, then reuse them for live demos.

## 1. Create the Bots

1. Open Hermes Desktop → **Bots** → **New Agent**.
2. For each Bot, open **Advanced** and paste the matching file into its custom **SOUL.md**. Create four adviser Bots from `agents/` and one neutral moderator from `council/moderator.md`.
3. Give the Bots short, distinct titles and descriptions so their lenses are obvious in the room.
4. For a fair first demo, use the same model/provider for every Bot. Keep replies brief; five agents can use more tokens and take longer than one chat.
5. Create a **New Group Chat** with the four advisers and moderator (five Bots total; Hermes group chats support 2–6 members).

If you want the simplest setup, use only the four advisers and ask the user to synthesize with `council/moderator.md` afterward.

## 2. Run this council-only demo first

Paste this into the group chat:

> @all Follow `council/protocol.md`. This is a hypothetical scenario; do not present its assumptions as market facts.
>
> A one-person consultancy is considering a two-week paid pilot to help independent dental clinics follow up on unanswered inquiries. The consultant has a list of 10 clinics to contact, a $500 test budget, no signed buyers, and no validated demand. No real patient information will be collected or used.
>
> Each adviser: give a short independent go/no-go position, one assumption, and one risk. Then challenge the strongest opposing argument and say whether you update. The moderator should finish with one 7-day experiment, a measurable stop/go rule, and one safeguard. Do not invent pricing benchmarks, market statistics, customers, or testimonials. Keep each reply under 120 words.

This should make the disagreement visible without needing research setup. The group chat can run multiple serial rounds, so concise instructions help keep the demo moving.

## 3. Add the research step

HyperResearch is included as source, but it is **not a native Hermes research agent**. Its upstream workflow documents Claude Code and OpenAI Codex. For a research-backed Hermes demo:

1. Install the bundled CLI in an isolated environment using Python 3.11–3.13; use the bundled [`vendor/hyperresearch/README.md`](vendor/hyperresearch/README.md) for current requirements and setup:

   ```bash
   python3.13 -m venv .venv-hyperresearch
   source .venv-hyperresearch/bin/activate
   python -m pip install -e ./vendor/hyperresearch
   hyperresearch --help
   ```

2. In a separate project running a supported platform (Claude Code or Codex), follow HyperResearch's README to configure and run a bounded research question. Save the report and sources.
3. Attach or paste the report into the Hermes group chat and ask all four seats to use it as evidence—while flagging unsupported claims, counterevidence, and gaps.
4. Ask the moderator for a final recommendation and identify which new evidence changed any seat's view.

Do not run HyperResearch's setup command in this council repository unless you want it to install its generated research files here. Bundling the code does not install dependencies, configure credentials, or launch research. HyperResearch's source is not currently wired into Hermes; connecting its MCP server would expose vault tools, not automatically run its complete research pipeline.

## Demo tips

- Start with the council-only scenario; add research only after the group debate works.
- Keep the same facts for all agents and use one model to reduce confounding.
- Show the strongest disagreement, not just the moderator's conclusion.
- Ask one follow-up: “What evidence would change your mind?”
- Avoid real customer, health, financial, or confidential data in a public demo.
