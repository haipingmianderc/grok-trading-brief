# grok-trading-brief

A tiny Python CLI that turns a market snapshot into a short Chinese
trading brief — written by **Grok**, via the xAI API.

Built by Derrick ([@Karl4456](https://x.com/Karl4456) on X,
`haipingmianderc` on GitHub) as a small, honest demo of building
with Grok. It is not a trading bot, not a signal service, and not
investment advice.

## What it does

You give it a few numbers — BTC, NVDA, the Shanghai index, anything
else you add to the JSON — and it asks Grok to write one short,
hook-first note in the style of a trading record: one hook, the
numbers, one takeaway. That's it.

Example input:

```json
{"date": "2026-12-05", "btc_usd": 44262, "nvda_usd": 138.81,
 "nvda_change_pct": -7.81, "shanghai": 3618.69, "shanghai_change_pct": -1.24}
```

## How Grok is used

- One call to the xAI OpenAI-compatible endpoint
  `https://api.x.ai/v1/chat/completions`
- System prompt: [`prompts/brief_prompt.md`](prompts/brief_prompt.md)
  (short, hook-first, Karl-style note, with a "not investment advice"
  line)
- Model: `grok-4.7` by default — the current flagship listed on
  [docs.x.ai/docs/models](https://docs.x.ai/docs/models), verified
  2026-12-05. Override with `GROK_MODEL` or `--model`.
- No other AI is involved. `--demo` makes **no API call at all** and
  prints a clearly labelled templated format sample instead.

## How to run

```bash
pip install -r requirements.txt
cp .env.example .env   # then put your key in .env, or export it
export XAI_API_KEY="your-xai-api-key"

python3 brief.py --demo                          # no key needed
python3 brief.py --input snapshot.json           # live Grok brief
python3 brief.py --input snapshot.json --model grok-4.7
```

Without a key, the tool exits with a clear error telling you how to
set one — it never sends a request, and it never pretends a templated
demo is a Grok response.

## Config

| Variable | Meaning | Default |
|---|---|---|
| `XAI_API_KEY` | xAI API key (from https://console.x.ai) | — (required for live runs) |
| `GROK_MODEL` | Grok model name | `grok-4.7` |

Keys live in the environment or a local `.env` file only. Never
commit a real key — `.env` is not in this repo, and `.env.example`
is a blank template.

## Files

| File | What it is |
|---|---|
| `brief.py` | The CLI: reads the snapshot, calls Grok, prints the brief |
| `prompts/brief_prompt.md` | The system prompt sent to Grok |
| `examples/example-output.md` | Labelled example output (format sample, 2026-12-05) |
| `requirements.txt` | `requests` only |
| `.env.example` | Blank config template |

## Disclaimer

Output is a format sample / AI-generated note for illustration.
Not investment advice. Do your own research.
