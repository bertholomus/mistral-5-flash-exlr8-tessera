# Mistral-5-Flash recipes for Tessera

<!-- banner:start -->
![Mistral 5 Flash recipes for Tessera](docs/banner.svg)
<!-- banner:end -->

Tested settings for running Mistral 5 Flash with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

**[Speed](#measured-speed) · [Run it](#run-a-recipe) · [Connect your app](#connect-your-app) · [Answer quality](#answer-quality) · [The weights](#the-weights) · [License](#license)**

## Measured speed

<!-- speeds:start -->
| Hardware | Recipe | 1<br>session | 8<br>sessions | Prefill,<br>32K | Context | KV tokens |
|---|---|---|---|---|---|---|
| Mac&nbsp;Studio, 256&nbsp;GB | [Mistral 5 Flash k3](#mac-studio-256-gb-mistral-5-flash-k3) | **57.6** | **123.1** | **1,222** | 1M | 2,097,152&nbsp;fp8 |

Speeds are tok/s. One session writes code. With more sessions, the number is the total of all of them. Prefill is reading a new prompt. How each one was measured is on its card.
<!-- speeds:end -->

## Run a recipe

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights.

<!-- recipes:start -->
### Mac Studio, 256 GB: Mistral 5 Flash k3

[![Mistral 5 Flash k3 on Mac Studio, 256 GB: 57.6 tok/s for one session, 123.1 tok/s in total for 8 sessions, 1,222 tok/s prefill, 1M tokens of context](docs/cards/mac-studio-256gb.svg)](mac-studio-256gb/)

```bash
ulimit -n 10240   # macOS allows 256 open files by default, and loading can need more
tesserax --recipe git+https://github.com/bertholomus/mistral-5-flash-exlr8-tessera#6380d27ec60655c3a716b3265c55f2cfdd6f7721 serve
```

Tested: 2026-12-23 on an M5 Ultra with tesserax 0.8.20. 16 sessions ran for 43 minutes: 248 requests finished with no errors. In a second test with the KV memory at its full 2,097,152 tokens, at least 14% of memory (36 GiB) stayed free.

**[Recipe and full results](mac-studio-256gb/)**
<!-- recipes:end -->

## Connect your app

Any app that speaks the OpenAI API works. Start the recipe with `--host 0.0.0.0 --port 8000`, then use `http://<your-machine>:8000/v1` as the address and `mistral-5-flash` as the model name.

```bash
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "mistral-5-flash", "messages": [{"role": "user", "content": "Write a haiku about winter."}]}'
```

<!-- quality:start -->
## Answer quality

### BusinessMark

[![BusinessMark results](docs/businessmark.svg)](https://github.com/kindlingai/businessmark/blob/main/leaderboard/LEADERBOARD.md)

[BusinessMark](https://github.com/kindlingai/businessmark) gives the model office jobs such as bookkeeping and booking calls. The strictest number is the first one: a job counts only when all 3 tries are right. This is our own run with this repo's recipe, with thinking on. Our test script stopped the server too early the first time, so 11 of the 72 tries lost their connection. We ran those 11 again, as the BusinessMark rules ask. The original model has no BusinessMark score yet, so we cannot say how much the smaller weights matter here.

### RealMark

![RealMark results](docs/realmark.svg)

[RealMark](https://github.com/kindlingai/realmark) times the short back-and-forth steps an agent makes on a long history, with 1, 2 and 4 sessions.
<!-- quality:end -->

<!-- weights:start -->
## The weights

| Weights | Bits per expert weight | Size | KL from the original | Same top token |
|---|---|---|---|---|
| **EXLR8 k3** (used here) | 3.00 | 170.6 GiB | 0.0188 | 94.9% |
| EXLR8 bit275 | 2.75 | 158.7 GiB | 0.0228 | 94.3% |
| EXLR8 bit250 | 2.50 | 146.9 GiB | 0.0383 | 92.9% |
| EXLR8 bit225 | 2.25 | 135.1 GiB | 0.0509 | 91.7% |
| EXLR8 k2 | 2.00 | 123.3 GiB | 0.0616 | 90.6% |

KL measures how far the answers drift from the original model: lower is closer. Same top token is how often both models rate the same next token highest. k3 is the largest version in the weights repo, and the closest to the original. The repo also has a smaller k1p5, which we did not measure. Sizes are the text weights as listed there. The server also needs memory for the KV and its own work.

**These scores are our own measurement, not results from the [QuantMark](https://github.com/kindlingai/quantmark) board, so please do not compare them with board numbers.** We used 206,411 tokens from QuantMark's public test set for Mistral 5 Nano. The original model and these weights both ran in tesserax 0.8.23 on four RTX PRO 6000 cards.

**What the names mean.** [EXLR8](https://github.com/kindlingai/exlr8) is Kindling AI's weight format. It stores the experts, which are most of the model, in a few bits each. k3 means 3 bits per expert weight, and bit250 means 2.5 bits on average.
<!-- weights:end -->

## Links

- Every recipe and its numbers: [bertholomus.com/recipes](https://bertholomus.com/recipes/)
- Help: [Kindling AI Discord](https://discord.gg/8EAvYPV2rE)
- Weights: [kindlingai/mistral-5-flash-422b-exlr8](https://huggingface.co/kindlingai/mistral-5-flash-422b-exlr8/tree/27301235d8bedbdb7d6519d2c9831ba389eeb4e0)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are MIT. The model weights use the [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/kindlingai/mistral-5-flash-422b-exlr8/blob/27301235d8bedbdb7d6519d2c9831ba389eeb4e0/LICENSE.md).
