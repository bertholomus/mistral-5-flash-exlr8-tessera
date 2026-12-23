# Mistral-5-Flash recipes for Tessera

Recipes by Bertholomus AI for running Mistral 5 Flash (422B) with [Tessera](https://github.com/kindlingai/tessera). Each recipe pins its weights to one commit and states its KV size, so it runs the same way every time.

## Tested recipes

Install tesserax 0.8.20 or newer. If `tesserax --version` shows an older one:

```bash
npm install -g @kindlingai/tessera@0.8.20
```

Then copy the command for your hardware. The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

<!-- recipes:start -->
<!-- recipes:end -->

## More

- Weights: [kindlingai/mistral-5-flash-422b-exlr8](https://huggingface.co/kindlingai/mistral-5-flash-422b-exlr8/tree/27301235d8bedbdb7d6519d2c9831ba389eeb4e0)
- To change a recipe, clone this repo, edit its `recipe.toml`, and run `tesserax --recipe ./<folder> serve`.

## License

Recipe files are MIT. The model weights use the [Mistral 5 Ecosystem Open-Weight License](https://huggingface.co/kindlingai/mistral-5-flash-422b-exlr8/blob/27301235d8bedbdb7d6519d2c9831ba389eeb4e0/LICENSE.md).
