# LangChain Updated

Hands-on Jupyter notebooks for **LangChain v1**, using Groq's `openai/gpt-oss-20b` model.

## Notebooks

All notebooks live in [`UpdatedLangchain/`](UpdatedLangchain/):

| # | Notebook | Topics |
|---|---|---|
| 1 | [`1-langchainagents.ipynb`](UpdatedLangchain/1-langchainagents.ipynb) | Chat model setup, creating an agent with `create_agent` and a tool |
| 2 | [`2-StreamingAndBatching.ipynb`](UpdatedLangchain/2-StreamingAndBatching.ipynb) | Streaming tokens with `stream()`, parallel requests with `batch()` |
| 3 | [`3-tools.ipynb`](UpdatedLangchain/3-tools.ipynb) | Defining tools with `@tool`, `bind_tools`, the tool execution loop |
| 4 | [`4-messages.ipynb`](UpdatedLangchain/4-messages.ipynb) | Text vs message prompts, `SystemMessage`, `HumanMessage`, `AIMessage`, `ToolMessage` |
| 5 | [`5-StructureOutput.ipynb`](UpdatedLangchain/5-StructureOutput.ipynb) | Structured output with Pydantic, TypedDict and dataclasses |
| 6 | [`6-middleware.ipynb`](UpdatedLangchain/6-middleware.ipynb) | `SummarizationMiddleware` with message and token based triggers, `HumanInTheLoopMiddleware` for approving, editing or rejecting tool calls |

## Setup

This project is managed with [uv](https://docs.astral.sh/uv/).

```bash
# 1. Install dependencies into .venv (includes ipykernel for Jupyter)
uv sync

# 2. Create your .env file from the template and add your Groq API key
cp .env.example .env
```

Get a free Groq API key at <https://console.groq.com/keys>.

Then open a notebook in VS Code or Jupyter and select the **`.venv`** Python interpreter as the kernel.

### Without uv

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt ipykernel
```

## Managing dependencies

```bash
uv add <package>          # add a dependency
uv add --dev <package>    # add a development-only dependency
uv export --no-hashes --no-dev --no-emit-project -o requirements.txt   # refresh requirements.txt
```

`pyproject.toml` and `uv.lock` are the source of truth. `requirements.txt` is generated from them for pip users.

## Project structure

```
.
├── UpdatedLangchain/   # the notebooks
├── .env.example        # template for API keys (copy to .env)
├── .gitignore
├── .python-version     # Python version used by uv (3.11)
├── pyproject.toml      # project metadata and dependencies
├── uv.lock             # exact locked versions
└── requirements.txt    # pip-compatible export of uv.lock
```
