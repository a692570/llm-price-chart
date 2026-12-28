# LLM API Price Tracker

Live page: https://a692570.github.io/llm-price-chart/

Output price per 1M tokens (USD) for 11 providers, Jan 2025 to Dec 2026, tracked tier by tier (Opus against Opus, Sonnet against Sonnet, Flash against Flash). Every number on the page is computed from the `L` array in `index.html`.

## How the data is built

- `data/sources/*.json` holds the verified per-tier price history for each provider. Every point has a month index, the model, the output price, a VERIFIED or UNVERIFIED status, a source URL and a note.
- `data/build_data.py` turns those files into the `L` array (run from the repo root: `python3 data/build_data.py out.json`). It prints one summary line per lineage for review.
- A month's value is the price in effect on the last day of that month. Dec 2026 is the live pricing page on 28 Dec 2026. Nov 2026 was read on 18 Nov and rechecked against archived pages from the end of that month.
- Standard tier, text output, lowest input-length bracket, non-thinking output where thinking and non-thinking differ. Batch, flex, priority and cached rates are excluded.
- Sources are provider pricing pages and changelogs, launch posts, and archived copies of those pages. Several archived pricing pages are stale or incomplete, so the notes in each JSON file name the snapshot each point rests on.

## What is on the page

- A lineage is one named tier followed across model generations, including renames (Claude Sonnet 3.5 to Sonnet 5.6, Gemini 1.5 Pro to Gemini 4 Carbon, Kimi K2 to K3.1 Pro). The board and the three headline numbers use lineages with at least 3 months of history.
- The history cards give each tier its own row on a shared time axis. Every row uses the same 30x log window, centred on that tier's own price range, so a 2x move is the same height in every row; absolute levels are read from the price labels.
- Headline numbers use only points confirmed from a dated source. Tiers whose first or last price is UNVERIFIED stay on the board (dashed ring, or a dashed line on the history card when the price has not moved) and are left out of the counts.
- The first headline number counts tiers that have a price in the last charted month. Tiers that ended earlier stay on the board and the history cards with a square at their last listed price, and still count towards the repricings and the largest rise and cut.
- Lineages under 3 months appear on the history charts only. There are none in Dec 2026: Muse Wonder and MiniMax Flash reached 3 months and joined the board. The first MiniMax Flash price is UNVERIFIED, so that tier is left out of the counts.
- A tier can leave and return. MiniMax Highspeed has no Nov 2026 price: M2.7 highspeed was gone by 18 Nov and M4 highspeed launched in Dec. The line has a gap, and the change is measured from the last listed price.
- OpenAI Frontier (GPT-4o, GPT-4.1, GPT-5 to GPT-5.5, Jan 2025 to Jun 2026) is the model OpenAI called its most capable at each point, so it crosses tiers. It is drawn on the history chart and left out of the board, the counts and the repricing list. From Jul 2026 OpenAI's named tiers (Astra, Sol, Terra, Luna) take over.

## Tier decisions

- Tier names are each provider's own. No tier is mapped onto another provider's, and no old tier is joined to a new one.
- OpenAI Mini and Nano are followed as their own lines (GPT-4o mini to GPT-5.4 mini, GPT-4.1 nano to GPT-5.4 nano). OpenAI publishes no mapping from them to Terra or Luna, so they are not joined.
- Google Pro runs 1.5 Pro, 2.5 Pro, then 3 Pro and 3.1 Pro (preview-only at $12 from Nov 2025; no Gemini 3.x Pro reached GA), then Gemini 4 Argon (Oct 2026) and Carbon (Nov 2026). Google dropped the Pro name for Gemini 4 and publishes no mapping; Argon was labelled its flagship reasoning model on the 1 Nov 2026 pricing page. Flash runs 1.5, 2.0, 2.5, 3 Flash (preview, $3.00 from 17 Dec 2025; Mar to Apr 2026 not confirmed), 3.5 to 3.8, then Gemini 4 Hydrogen ($7.50), whose migration guide points from 3.8 Flash, and Gemini Helium ($7.50, 18 Dec 2026), which the changelog says succeeds Hydrogen. Google now writes Gemini 4 Carbon as Gemini Carbon; the model ID is unchanged. Gemini 4 Neon ($15) is not mapped to any tier.
- Meta is one line from Llama 4 Maverick to Muse Spark. Press coverage describes Muse Spark as the replacement for Llama 4 Maverick; Meta publishes no tier mapping. Scout stays its own line and ends in Nov 2026: Together listed $0.59 on 20 Nov and by 2 Dec its page said "contact for pricing". Llama before Llama 4 (3.1 and 3.3, Jan to Mar 2025) is not researched, so the Meta lines start in Apr 2025.
- Kimi is one line: K2, K2.5, K2.6, K2.7 Code (to Jun 2026), K3, K3.1 Pro. K2.7 Code stays listed after K3 as a coding variant and is not charted separately.
- xAI Grok Code ends in Oct 2026. Grok Build 0.1 reached end of life on 19 Nov 2026, so it had no price at the end of that month.
- MiniMax M-series runs to M4 ($3.10, 3 Dec 2026). M3 stays listed as a legacy model at $1.20.
- GLM-5.4 enters in Dec 2026. It was announced in Nov, but the pricing page had no GLM-5.4 price on 30 Nov.
- Not charted: Muse Ember ($0.50, 9 Nov 2026; Ember 1.1 at $0.35 in Dec), Gemini 4 Neon ($15), and a GPT-6 Terra (none exists). New in Dec 2026 and in no existing tier: Kimi K3.2 Flash ($1.20, the first Flash model from Kimi), Mistral 5 Flash ($0.60, preview) and Mistral 5 Nano ($0.30, preview). Mistral Small 4 is still listed and Mistral publishes no mapping from it. Their prices are in `data/sources`.

## Price caveats, shown on the page as labels

- Gemini 3.7 Flash, 3.8 Flash, Gemini 4 Argon and Gemini 4 Carbon carry "(intro price)": $3.75 (Flash) until Dec 31 2026 then $7.50, and $10 (Argon, Carbon) until Nov 30 2026. Carbon is $20 from Dec 2026 and loses the label.
- DeepSeek V4 Flash, V4.1 Flash and V4 Pro carry "(peak rate)" from Aug 2026. Peak and off-peak pricing began 16 Aug 2026; the off-peak rate is half. The chart uses the peak rate.
- Meta's Llama 4 Maverick and Scout carry "(host list)". They are Together's list prices, not Meta's. Meta had no first-party paid API until Muse Spark in Jul 2026, so the Maverick to Muse Spark step ($0.85 to $4.25) is partly a change from host price to Meta's own price.
- Dashed segments are prices the research could not confirm from a fetched page: Kimi K2 (first nine months), Qwen Plus and Turbo/Flash (Apr to Jun 2026, inferred from the Jul 2026 snapshot and model IDs), Mistral Small 3.1 (Mar to Apr 2025), xAI Grok Code (Apr 2026), Llama 4 Scout (Apr to May 2026) and MiniMax M3.1 Flash (Oct 2026).

## Other notes

- Haiku 5.5 is $0.50 against Haiku 4.5 at $5. Haiku 5.5 uses a newer tokenizer that produces about 30% more tokens for the same text, so cost per document fell less than 90%.
- Qwen figures are the Alibaba Model Studio International (Singapore) page. Qwen3.7-Max at $3.75 on the previous version of this page was not found on any snapshot, so it is dropped.
- Mistral Large 4 at $4.18 (preview, Oct 2026) became $2.10 at GA on 5 Nov 2026. The changelog mentions a launch discount, but no fetched page shows a discounted rate, so which of the two was the list rate is not settled.
- GLM-4.5 launched on 28 Jul 2025 per the changelog; the archived pricing page showing it is dated 5 Aug, so Jul 2025 rests on the changelog date.
- OpenAI GPT-5.6 Sol was $20 on the Nov 2026 page and the changelog called it promotional. It is back at $30 on the page of 28 Dec 2026. The Sol line had moved to GPT-6.1 Sol by then.
- Earlier versions of the page charted one most-capable model per provider. The research corrected several of those values. Anthropic Aug to Oct 2025 was a tier switch from Opus ($75) to Sonnet ($15), Google Jan to Apr 2025 was a Flash price, OpenAI Dec 2025 to Feb 2026 was GPT-5.2 at $14 (not GPT-4.1 at $8), DeepSeek Mar 2025 had no $0.88 rate, and Kimi K2 is $2.50 (not $2.20). The full list is in the `discrepancies` field of each JSON file.

## Sources

developers.openai.com/api/docs/pricing, platform.claude.com/docs/en/about-claude/pricing, aistudio.google.com/docs/pricing (moved from ai.google.dev/gemini-api/docs/pricing), api-docs.deepseek.com/quick_start/pricing, docs.x.ai/developers/pricing, dev.meta.ai/docs/pricing-rate-limits, platform.kimi.ai/docs/pricing, docs.mistral.ai, alibabacloud.com/help/en/model-studio/model-pricing, docs.z.ai/guides/overview/pricing, platform.minimax.io/docs/pricing/overview, together.ai/models/llama-4-scout, and archived copies of each.
