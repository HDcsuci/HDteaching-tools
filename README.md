# HDteaching-tools

Open teaching materials for business analytics, machine learning and generative AI, from the MS in Business Analytics program at California State University Channel Islands.

Maintained by [Hua Dai](https://huadai.site), Professor of Management Information Systems and designer of the CSUCI MS in Business Analytics. Research tools are in the companion repo [HDresearch-skill](https://github.com/HDcsuci/HDresearch-skill).

## What is here

| Folder | Contents |
| --- | --- |
| [msba-dataverse-labs](msba-dataverse-labs/) | Labs from MSBA Dataverse: 7 Python notebooks, 5 SQL guides, 6 machine learning modules, and 39 AI-powered analytics labs, with practice datasets |
| [genai-llm-starter](genai-llm-starter/) | 5 notebooks for a first course on LLMs in business: API calls, prompt patterns, structured output, a tool-using agent, and evaluation |
| [curriculum-benchmarking](curriculum-benchmarking/) | Text-mining toolkit for benchmarking analytics curricula (released with the JISE article, Spring 2027) |

## Quick start

```bash
git clone https://github.com/HDcsuci/HDteaching-tools.git
cd HDteaching-tools
pip install -r requirements.txt
jupyter lab
```

Open any notebook in `msba-dataverse-labs/python/` and run the cells in order. The practice datasets in `msba-dataverse-labs/data/` are synthetic and contain no real people or companies.

## Using these materials in your course

You are welcome to use, adapt and share these labs in your own teaching under the MIT license. A short credit is appreciated:

> Dai, H. (2026). *HDteaching-tools: Open labs for business analytics and generative AI* [Teaching materials]. GitHub. https://github.com/HDcsuci/HDteaching-tools

The AI-powered analytics labs ask students to check AI outputs by hand. Keeping that step is recommended.

## License

MIT. See [LICENSE](LICENSE).
