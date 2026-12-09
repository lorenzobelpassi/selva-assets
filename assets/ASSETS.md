# Image assets — provenance

One photo per campaign, re-cut per channel ratio. Consistency is the rule; each platform gets its own spec.

## "Margin post" — Thu 10 Dec 2026

| File | Used for | Spec | Source | License |
|---|---|---|---|---|
| ig_selva_cost_post_1080x1350.jpg | Instagram 12:15 | 1080x1350 (4:5, left-biased so the chef keeps headroom) | StockSnap, Michael Browning, "Restaurant Kitchen" | CC0 |
| li_selva_cost_post_1200x628.jpg | LinkedIn page 08:10 | 1200x628 (1.91:1, top-anchored so the head is intact) | same original | CC0 |
| kitchen_orig_5184x3456.jpg | master | 5184x3456, 3.88 MB | same | CC0 |

Hosted on GitHub (public repo `lorenzobelpassi/selva-assets`):
- IG: https://raw.githubusercontent.com/lorenzobelpassi/selva-assets/main/assets/ig_selva_cost_post_1080x1350.jpg
- LinkedIn: https://raw.githubusercontent.com/lorenzobelpassi/selva-assets/main/assets/li_selva_cost_post_1200x628.jpg

Publish with `~/.hermes/linkedin_ops/publish_asset.sh <file>` (copies into the clone at `~/.hermes/selva-assets`, commits, pushes, prints the raw URL). Buffer asset status: ready for both.

## Superseded / rejected

| File | Why |
|---|---|
| CC0 "CIA Copia" kitchen (4:5 + 1.91:1) | Correct spec and clean, but the user preferred the chef-from-behind frame |
| kitchen_a/b/c.jpg (960x640 thumbs) | Too small for a 4:5 cut — superseded by the 5184px original |
| DZ6 "busy kitchen" (Commons) | Identifiable chef faces, CC BY-SA (share-alike on the crop) |
| Earls Miami interior (Commons) | CC BY, usable with credit, but another restaurant's dining room |

## Rules

- Instagram feed: 1080x1350 (4:5). LinkedIn: 1200x627 (1.91:1).
- One photo, multiple cuts — never two different photos across channels in the same week.
- Real photographs only. No AI-generated imagery, ever.
- License order of preference: CC0 / public domain -> CC BY (credit in caption) -> avoid CC BY-SA for brand assets.
- Crop to protect the subject: check headroom after cutting, never clip a head or a limb at the frame edge.
- Reject identifiable faces, competitor branding, legible logos. Verify every final crop with vision before scheduling.
- Produce the exact pixel spec BEFORE the post exists; fix a wrong image with editPost, not by deleting the post.
- Keep the full-resolution original alongside the cuts — re-crops must never start from a 960px thumbnail.
