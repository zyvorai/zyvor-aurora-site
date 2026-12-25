<img src="docs/assets/hero.svg" width="100%" alt="Aurora: Point it at your docs. Get an AI salesperson.">

# Aurora

<p align="center"><b>Sales answers grounded in your docs, published only when a person says yes.</b></p>

Aurora turns your product documentation into an AI salesperson for go-to-market teams: answers grounded in your docs, SEO scoring, and publishing only after a person approves it.

This repository hosts the public [download page](https://zyvorai.github.io/zyvor-aurora-site/). The container images and Helm chart are on GitHub Container Registry. The source code is not here.

## Quickstart

To try it on a Kubernetes cluster with Helm (the chart's test mode bundles Postgres and Qdrant; it is not for production):

```bash
helm install aurora oci://ghcr.io/zyvorai/charts/aurora --version 0.2.0 \
  -n aurora --create-namespace \
  --set poc.enabled=true --set workers.enabled=false
kubectl -n aurora rollout status deploy/aurora-web
kubectl -n aurora port-forward svc/aurora-web 3000:3000
```

Open <http://localhost:3000> and sign in with the demo account `marketing@zyvor.dev` / `Admin@321`. Do not expose an install that still uses it. To use an OpenAI-compatible model, add `--set llm.provider=openai --set llm.openaiApiKey=...`.

Outside test mode the chart bundles no databases: you supply their addresses under `env` in the chart values. Images: `ghcr.io/zyvorai/aurora-api` and `ghcr.io/zyvorai/aurora-web`.

**Mac app:** the download page lists `Aurora-0.2.0.dmg`, but this repository has no published release yet, so that download does not work.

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
