# Mistral-5-Flash recipes for Tessera

Recipes by Bertholomus AI for running Mistral 5 Flash (422B) with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1 session | Many sessions | Prefill | Context | KV tokens |
|---|---|---|---|---|---|---|
| Mac Studio, 256 GB | [Mistral 5 Flash k3](#mac-studio-256-gb-mistral-5-flash-k3) | **57.6** | **123.1** (8 sessions) | **1,222** (32K) | 1M | 2,097,152 fp8 |

Speeds are tok/s. One session writes code; many sessions are the total of all of them; prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware below. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
### Mac Studio, 256 GB: Mistral 5 Flash k3

[![Mistral 5 Flash k3 on Mac Studio, 256 GB: 57.6 tok/s for one session, 123.1 tok/s in total for 8 sessions, 1,222 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
tesserax --recipe git+https://github.com/bertholomus/mistral-5-flash-exlr8-tessera#6380d27ec60655c3a716b3265c55f2cfdd6f7721 serve
```

Needs tesserax 0.8.20 or newer. Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 16 sessions ran for 43 minutes: 248 requests finished with no errors. In a second test with the KV memory at its full 2,097,152 tokens, at least 14% of memory (36 GiB) stayed free.

**[Recipe and full results](mac-studio-256gb/)**
<!-- recipes:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- The engine: [kindlingai/tessera](https://github.com/kindlingai/tessera)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/mistral-5-flash-422b-exlr8](https://huggingface.co/kindlingai/mistral-5-flash-422b-exlr8/tree/27301235d8bedbdb7d6519d2c9831ba389eeb4e0)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are MIT. The model weights use the [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/kindlingai/mistral-5-flash-422b-exlr8/blob/27301235d8bedbdb7d6519d2c9831ba389eeb4e0/LICENSE.md).
