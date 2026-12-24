# Mistral 5 Flash on a 256 GB Mac Studio

Runs Mistral 5 Flash k3 with 2,097,152 tokens of FP8 KV shared by up to 16 sessions, up to 1M tokens of context per session, and MTP auto speculative decoding. Text only (no vision tower).

## Run it

You need a Mac Studio with 256 GB of memory, about 195 GB of free disk, and tesserax 0.8.20 or newer.

The main [README](https://github.com/bertholomus/mistral-5-flash-exlr8-tessera#readme) has the one-line command. From a clone of this repo:

```bash
ulimit -n 10240
tesserax --recipe ./mac-studio-256gb serve
```

The first line matters on a Mac. macOS lets a Terminal window open 256 files at a time, and loading the weights can need more. If tesserax stops with "Too many open files", this is why.

The first start downloads the weights. Add `--host 0.0.0.0 --port 8000` to reach the server from other machines.

## Measured speed

M5 Ultra, tesserax 0.8.20, 2026-12-23, low reasoning effort (`--effort low`). Measured after the 43-minute load test below.

| Test | Result |
|---|---|
| One session, code | 57.6 tok/s |
| One session, prose | 55.1 tok/s |
| One session, structured output | 79.6 tok/s |
| 2 / 4 / 8 sessions, total | 73.0 / 80.9 / 123.1 tok/s |
| Reading an 8K / 32K / 128K prompt | 1,018 / 1,222 / 1,208 tok/s |

The run passed count to 200 (3 of 3) and found the hidden fact in a 128K prompt.

## Load tests

**43 minutes of mixed work.** 16 sessions ran at once with short, 8K, 32K and 128K prompts (up to 158K tokens) and thinking off.

- 248 requests finished with no errors, after reading 7.9 million prompt tokens.
- Of 90 lookup questions, 88 were answered right.
- The KV memory grew to 1,048,576 tokens in this test, and at least 19% of memory stayed free.

**Full KV.** 16 sessions sent prompts of about 77K to 105K tokens until the server had set aside its full KV memory (2,097,152 tokens). Then mixed prompts ran for 10 more minutes.

- Memory stayed level, with 14% to 19% free. The lowest point was 14%, about 36 GiB.
- 13 of 53 requests were cancelled by our test program, because it only waits 10 minutes for an answer. The server itself reported no errors.

## Waiting times

Long prompts are read one after another, at about 1,200 tokens per second. With 16 sessions that all send prompts of 75K tokens or more, the last one can wait over 10 minutes for its first word. Set long timeouts in your client, or use fewer sessions for long prompts.
