<img src="docs/assets/hero.svg" width="100%" alt="Aurora: Point it at your docs. Get an AI salesperson.">

# Aurora

<p align="center"><b>Sales answers grounded in your docs, published only when a person says yes.</b></p>

Aurora turns your product documentation into an AI salesperson for go-to-market teams: answers grounded in your docs, SEO scoring, and publishing only after a person approves it.

This repository hosts the public [download page](https://zyvorai.github.io/zyvor-aurora-site/). Test builds are attached to the [releases](https://github.com/zyvorai/zyvor-aurora-site/releases). The source code is not here.

## Try it

Needs Docker with Compose (macOS or Linux), about 4 GB of free RAM, and [Ollama](https://ollama.com) or an OpenAI-compatible key for the AI features.

```bash
curl -fsSL https://github.com/zyvorai/zyvor-aurora-site/releases/download/v0.3.0/try-aurora.sh | bash
```

This downloads the [0.3.0 release](https://github.com/zyvorai/zyvor-aurora-site/releases/tag/v0.3.0) images, checks them against `SHA256SUMS`, starts Aurora on <http://localhost:3000> and tells you where to find the first password. Data stays on your computer. Keep it on localhost: this is for testing, not production.

For Ollama: `ollama pull llama3.1:8b && ollama pull nomic-embed-text`. For a hosted model, set `OPENAI_API_KEY` before running.

## New in 0.3.0

- **Ask Aurora:** answers from your documentation, with citations.
- **Claim checker:** marks each factual sentence of a draft as backed, conflicting or not found.
- **Deal coach:** a suggested next step and an editable follow-up email.
- A redesigned light and dark interface.

![Claim checker](assets/ask-aurora.jpg)

![Deal coach](assets/deal-coach.jpg)

## How it works

```mermaid
flowchart LR
  D[Your product docs] --> A[Grounded answers]
  A --> S[SEO scoring]
  S --> H{A person approves?}
  H -- yes --> P[Publish]
```

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
