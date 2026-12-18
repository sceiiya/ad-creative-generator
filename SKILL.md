---
name: ad-creative-generator
description: Create original advertising images, GIFs, and videos sized for website ad slots from a brief, dimensions, or visual references.
---

# Ad Creative Generator

Produce a usable creative for each requested slot. Start with the advertiser, offer, destination, audience, brand assets, required wording, output format, and the target site's actual slot sizes. If the user supplies screenshots or media, inspect them and identify the desired palette, composition, pacing, typography, and placement. Treat them as inspiration. Reproduce protected logos, characters, artwork, or an entire reference composition only when the user supplies it as owned or licensed material.

## Slot planning

For the included example profile, read [references/slot-profile.md](references/slot-profile.md). For any other site, inspect its slot specification or ask for dimensions. Match the precise ratio accepted by each slot. Make separate compositions for distinct ratios. Keep critical text and logos within a safe inner area and preview at the size readers will see. Prepare desktop and mobile variants when placement or readability changes.

Before generating media for a new request, show the exact width and height for each planned asset and ask the user to confirm or edit the size list. Do this even when a slot name implies a default size. If the user supplies custom dimensions, use only those sizes. If no dimensions are supplied, suggest the sizes from the requested site's profile and wait for confirmation. A confirmation applies to that batch, so do not ask again while making its variants. If the user changes sizes, reconfirm the revised list.

Recognize short requests such as `Ad 300x250 from this image`, `Ads 970x121, 300x600 · GIF · use this logo`, or `Ad for article card · two versions`. Treat `x`, `×`, and `by` as dimension separators. Infer the remaining creative direction from attached references and the conversation. Ask only for details that are needed to make a usable creative.

## Create

- Sketch one or more concepts from the brief. Keep the message short enough to read at the rendered size. Preserve the advertiser's required wording and destination.
- Use an available image or video generation tool to make the asset. For a reference edit, use the platform's image editing tool when available. If no generation tool exists, deliver a production ready prompt and layout specification, and say plainly that no media file was generated.
- For a GIF or video, define duration, frame size, frame rate, loop behavior, motion, and a clear first frame. Make important information visible without motion. Avoid rapid flashes. Keep text readable on small screens.
- Render variants for each requested slot. Do not stretch or crop a portrait asset into a horizontal slot. If adapting an existing creative, recompose it around the focal point.
- Inspect the exported file, its pixel dimensions, legibility, spelling, logo integrity, duration, and loop. Name each file by campaign, slot, device, dimensions, and version. Report the file format and dimensions with the deliverables.

## Delivery

Provide the actual files when tools permit. Include a concise manifest listing each slot, dimensions, format, destination URL, and suggested placement. Explain any missing source assets or unsupported format. Do not upload or publish to a site unless the user asks.
