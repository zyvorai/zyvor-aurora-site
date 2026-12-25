<img src="docs/assets/hero.svg" width="100%" alt="Aurora: Point it at your docs. Get an AI salesperson.">

# Aurora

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

## License

**Free, with no order** ([Aurora Site Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Price: INR 229,999 per workspace per year incl. 18% GST in India; US$2,320 per workspace per year excl. tax elsewhere. Buy: https://zyvor.dev/buy#aurora. Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Sales: sales@zyvor.dev
