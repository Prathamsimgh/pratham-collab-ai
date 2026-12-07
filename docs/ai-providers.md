# AI Providers

Pratham Collab AI talks to an LLM through one of two providers. Pick one —
the editor works the same either way, and without either key it runs in
demo mode (editing and collaboration still work, AI features are off).

## OpenAI (recommended)

- Sign up at [platform.openai.com](https://platform.openai.com) and create
  an API key.
- Set `OPENAI_API_KEY` in `.env.local`.
- Default model: `gpt-4o-mini`. Override with `OPENAI_MODEL` if you want a
  different model from the same account.
- Billing is pay-as-you-go; a small credit balance is enough for local
  development and testing.

## OpenRouter (alternative)

- Sign up at [openrouter.ai](https://openrouter.ai) and create an API key.
- Set `OPENROUTER_API_KEY` in `.env.local` instead of the OpenAI key.
- OpenRouter routes to many models behind one key, including free-tier
  models — useful when you want to try a model without an OpenAI account.
- Set `OPENROUTER_MODEL` to pick the model, e.g.
  `openai/gpt-4o-mini` or a free model such as `meta-llama/llama-3.1-8b-instruct:free`.

## Which one to choose?

| | OpenAI | OpenRouter |
|---|---|---|
| Setup | One key, one provider | One key, many models |
| Cost | Pay-as-you-go | Pay-as-you-go, plus free models |
| Model choice | OpenAI models only | Any model on the platform |

If both keys are set, the OpenAI key takes priority.

## Web search (optional)

The search agent uses Tavily: create a key at
[tavily.com](https://tavily.com) and set `TAVILY_API_KEY`. Without it,
the editor and AI chat still work — only web search is unavailable.
