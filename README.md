# Ad Creative Generator

An installable, platform independent skill for creating ad images, GIFs, and videos from a brief, brand assets, and optional references. An example slot table is included. The workflow also works for other websites when you provide their placement dimensions.

## Install

- **Codex or another agent that supports `SKILL.md`** — Install the folder or ZIP in the agent's skills directory, then invoke `ad-creative-generator`.
- **Claude** — Add the folder as a skill if your Claude environment supports skills. Otherwise, attach `SKILL.md` and `references/slot-profile.md` to a project and ask Claude to follow them.
- **Gemini** — Create a Gem and paste `SKILL.md` into its instructions. Add the slot reference as knowledge.
- **Grok or ChatGPT without skill installation** — Attach the two Markdown files to the conversation or project and ask the assistant to use them for the campaign.

Media generation depends on the image and video tools available in each product. A text only agent can prepare prompts and specifications.

## Example request

`Ad 300x250 from this reference` is enough to start. The skill will confirm the exact size before generating.

For more control, try `Ads 970x121 and 300x600 only. Make a still and looping GIF from these references.` The skill will produce only the confirmed sizes. You can also request a named slot, such as `Ad for article card`, then approve or change its suggested dimensions.
