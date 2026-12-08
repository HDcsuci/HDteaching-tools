# Generative AI and LLM tools: starter kit

Five short notebooks for a first course on using large language models in business analytics. They follow the arc of an
MSBA course on generative AI tools: first API call, prompt patterns, structured output, a simple agent, and evaluation.

| Notebook | You learn to |
| --- | --- |
| [01 First API call](01-first-api-call.ipynb) | Call a model from Python, read the response, track tokens |
| [02 Prompt patterns for analytics](02-prompt-patterns-for-analytics.ipynb) | Get reliable analysis with roles, steps, formats and few-shot examples |
| [03 Structured output](03-structured-output.ipynb) | Turn text into validated JSON rows for pandas |
| [04 Tool-use agent](04-tool-use-agent.ipynb) | Build an agent loop that calls a Python function, with an audit trail |
| [05 Evaluating LLM outputs](05-evaluating-llm-outputs.ipynb) | Measure accuracy and consistency, and set a human-review policy |

## Setup

```bash
pip install anthropic pandas tabulate
export ANTHROPIC_API_KEY="your-key"      # Windows: setx ANTHROPIC_API_KEY "your-key"
export LLM_MODEL="claude-sonnet-5-5"      # optional; any current model name works
```

The notebooks use the Anthropic Python SDK. The ideas carry over to any provider; only the client calls change.
Each run costs a small amount in API credits.

Notebooks 2 and 4 read `sales.csv` from `../msba-dataverse-labs/data/`, so keep the folders together.
