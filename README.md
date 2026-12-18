# Ad Creative Generator

An installable, platform independent skill for creating ad images, GIFs, and videos from a brief, brand assets, and optional references. The the example publishing system slot table is included. The workflow also works for other websites when you provide their placement dimensions.

## Install

- **Codex or another agent that supports `SKILL.md`** — Install the folder or ZIP in the agent's skills directory, then invoke `ad-creative-generator`.
- **Claude** — Add the folder as a skill if your Claude environment supports skills. Otherwise, attach `SKILL.md` and `references/slot-profile.md` to a project and ask Claude to follow them.
- **Gemini** — Create a Gem and paste `SKILL.md` into its instructions. Add the slot reference as knowledge.
- **Grok or ChatGPT without skill installation** — Attach the two Markdown files to the conversation or project and ask the assistant to use them for the campaign.

Media generation depends on the image and video tools available in each product. A text only agent can prepare prompts and specifications.

## Example request

Create a campaign for our homepage horizontal strip, article card, and sticky rail. Use these brand files and reference images. Make two concepts, each with a desktop still and a short looping motion version. Use the destination URL I provide. Keep all text legible on mobile.
