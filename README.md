# LangChainApps

Build Smarter AI Apps: Empower LLMs with LangChain.

## Summary

**LangChainApps** is a notebook-based workspace for building applications with **Large Language Models (LLMs)** using **LangChain**. It is designed to demonstrate how prompts, language models, and application workflows can be combined to create practical AI-powered tools.

LangChain helps developers build more capable LLM applications by providing reusable components for:

- Prompt templates and prompt management
- Calling and integrating language models
- Chains that connect multiple steps or model calls
- Retrieval and document-based question answering
- Tool and agent workflows
- Memory and conversational behavior

## What this repository can contain

As the project grows, this repository can be organized into Jupyter notebooks that demonstrate topics such as:

- Basic text generation and chat completions
- Retrieval-Augmented Generation (RAG)
- Conversational assistants with memory
- Document loading, splitting, embedding, and search
- AI agents that use tools
- Structured outputs and response parsing
- End-to-end LangChain applications

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/imrankhankhattak/LangChainApps.git
cd LangChainApps
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

**Windows:**

```bash
.venv\Scripts\activate
```

### 3. Install Jupyter and LangChain

```bash
python -m pip install --upgrade pip
python -m pip install jupyter langchain langchain-community
```

Notebook dependencies may vary by example. Install any additional packages shown in the relevant notebook.

### 4. Start Jupyter

```bash
jupyter notebook
```

Open the notebooks from the Jupyter interface and run the cells in order.

## Environment variables

Examples that call hosted model providers may require an API key. Store keys in an environment variable or local `.env` file rather than committing them to GitHub.

For example:

```bash
OPENAI_API_KEY=your-api-key
```

Common provider environment variables include:

- `OPENAI_API_KEY` for OpenAI models
- `ANTHROPIC_API_KEY` for Anthropic models
- `GOOGLE_API_KEY` for Google AI models

> Never commit API keys or other secrets to this repository.

## Project status

This repository is currently in an initial state and contains Jupyter Notebook content as the project is developed. Notebook examples and setup instructions should be updated as applications are added.

## Contributing

Contributions are welcome. When adding a notebook:

1. Keep it focused on one LangChain concept or application.
2. Add clear explanations around the code.
3. Document required packages and environment variables.
4. Remove API keys and sensitive information before committing.
5. Use descriptive filenames and keep outputs clean.

## License

No license is currently specified. All rights remain with the repository owner unless a license is added later.
