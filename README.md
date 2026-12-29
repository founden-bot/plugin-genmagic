# GenMagic image generation for TypingMind

A TypingMind plugin (HTTP action, same shape as TypingMind's own DALL-E 3 plugin) that makes images with any GenMagic
image model, on the person's own GenMagic API key. Requests declare `X-GenMagic-Client: typingmind-plugin/1.0.0`.

Install: TypingMind, Plugins, import from this repository's GitHub link (or paste plugin.json in the JSON editor), then
enter a GenMagic API key in the plugin settings (https://genmagic.co/get-api-key).

## API Pricing & Batch Video Quickstarts

- Interactive per-second video API calculators (Veo 3.1 Lite, Wan 3.0, HappyWan 45s, Seedance 2.5, Hailuo 3, Runway Gen-4.5): https://genmagic.co/video-api
- Full OpenAI-compatible API & remote MCP server docs: https://genmagic.co/developers

## Live Pay-As-You-Go Pricing (Dec 2026, No Subscription)

One GenMagic balance, with top-up credit valid for 12 months ($0.50 free verified starter credit, top-ups from $5, $0 billed on failed renders) powers every model:

- **Video:** [from $0.037/clip](https://genmagic.co/pay-as-you-go-ai-video-generator) (Veo 3.1, Seedance 2.0 & 2.5, Wan 3.0, HappyWan, Grok Imagine, Runway Gen-4.5)
- **Images:** [from $0.01/image](https://genmagic.co/pay-as-you-go-ai-image-generator) (Nano Banana 3, GPT Image 2.6 Sunburst, FLUX 3, Seedream 5)
- **Vector SVG & Cutouts:** [Recraft Vector SVG API](https://genmagic.co/svg-api) (from $0.075/SVG, $0.12 for V4.1 Vector) and [Background Removal API](https://genmagic.co/background-removal-api) ($0.015/image)
- **Music:** [Google Lyria 4 ($0.15/song) & Lyria 3 ($0.12/song, $0.06/30s clip)](https://genmagic.co/pay-as-you-go/lyria)
- **Unified OpenAI-compatible API:** [Pay-as-you-go AI API](https://genmagic.co/pay-as-you-go-ai-api) (`GET https://genmagic.co/api/v1/models`)
## Monthly Plans & Team / Agency Volume Packs

- **Pay-as-you-go credit packs ($5 to $1,000):** credit valid for 12 months, shared across all 450+ video, image, music, speech, and text models with instant VAT/tax-ID invoices at checkout ([pricing](https://genmagic.co/pricing#top-ups)).
- **Monthly Plans (+12% free credit every month + +12% on Auto Top-Up refills):** Pro ($18/mo for $20.16 credit), Studio ($49/mo for $54.88 credit), and Team & Agency ($149/mo for $166.88 credit), 60-day rollover, 1-click pause or cancel ([plans](https://genmagic.co/pricing#plans)).
- **Teams & Agencies:** up to 25 free seats sharing one prepaid credit balance on a single invoice ([agencies](https://genmagic.co/agencies)).

## Plans & Agency/Team Billing

Every model runs on one balance (pay-as-you-go top-ups from $5, valid for 12 months, or Monthly & Annual API/Studio plans):

| Plan | Monthly | Annual (2 months free, 12 months upfront) | Perks |
| --- | --- | --- | --- |
| **Pro** | $18/mo ($20 credit) | $180/yr ($216 upfront credit) | +12% Auto Top-Up refills, VAT/tax-ID invoices |
| **Studio** | $49/mo ($55 credit) | **$490/yr ($588 upfront credit)** | Zero monthly reset on annual pool, up to 25 free team seats |
| **Team & Agency** | $149/mo ($167 credit) | **$1,490/yr ($1,788 upfront credit)** | Zero monthly reset on annual pool, up to 25 free team seats, white-label API |

- **Agencies & production studios:** [genmagic.co/agencies](https://genmagic.co/agencies)
- **White-label AI video & image API (unbranded outputs, `X-Cost-Cents` per-call headers):** [genmagic.co/white-label-ai-video-api](https://genmagic.co/white-label-ai-video-api)
- **Claude & Gemini Agent SDKs:** `npm install claude-agent-sdk-genmagic google-adk-genmagic` / `pip install google-adk-genmagic`
