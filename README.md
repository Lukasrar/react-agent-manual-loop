# react-agent-manual-loop

A small Python study project that demonstrates how a ReAct-style agent loop works with local Ollama models. It includes two implementations: one using Ollama's chat API directly and one using LangChain's tool binding.

The examples answer shopping-product questions by repeatedly reasoning about the request, calling a product catalog tool, and applying a discount tier. LangSmith tracing is optional and can be enabled through environment variables.

## Included examples

- `main-raw-implementation.py`: manually constructs Ollama tool schemas and processes the ReAct loop.
- `main-manual-implementation.py`: uses LangChain `init_chat_model`, `bind_tools`, and `ToolMessage` to implement the same loop.

Both examples use a product catalog with:

| Product | Price |
| --- | ---: |
| Laptop | $1299.99 |
| Headphones | $149.95 |
| Keyboard | $89.50 |

Available discount tiers:

| Tier | Discount |
| --- | ---: |
| Bronze | 5% |
| Silver | 12% |
| Gold | 23% |

## Requirements

- Python 3.10 or newer
- [Ollama](https://ollama.com/) running locally
- The `qwen3:4b` model
- [uv](https://docs.astral.sh/uv/) for dependency and environment management

## Setup

Install Ollama, then pull the model used by both examples:

```bash
ollama pull qwen3:4b
```

Install the project dependencies:

```bash
uv sync
```

## Run

Run the LangChain implementation:

```bash
uv run python main-manual-implementation.py
```

Run the direct Ollama implementation:

```bash
uv run python main-raw-implementation.py
```

Both scripts demonstrate the maximum of 10 agent iterations and use this prompt:

```text
What is the price of a laptop after applying a gold discount?
```

## Optional LangSmith tracing

Create a `.env` file in the project root to enable LangSmith tracing:

```dotenv
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your-api-key
LANGSMITH_PROJECT=ReAct under the hood
```

Do not commit real API keys. The `.env` file is excluded by `.gitignore`.

## How it works

1. The system prompt gives the model strict rules for using tools.
2. The model asks for a product price with `get_product_price`.
3. It passes the returned price to `apply_discount`.
4. The tool result is appended to the conversation history.
5. The loop continues until the model produces a final answer or reaches 10 iterations.
