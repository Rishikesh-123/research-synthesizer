# Research Synthesizer

An early prototype of an AI research assistant: a LangChain agent that searches the web and uses Claude to read and synthesize what it finds, behind a Streamlit page.

## Status
Prototype. `app.py` currently sets up the imports (Streamlit, LangChain, Claude, DuckDuckGo search). The agent, its prompt and the interface are not built yet.

Planned:
- A tool-calling agent that runs web searches and reads results
- A synthesis prompt that returns a short answer with its sources listed
- A Streamlit page to enter a question and read the result

## Built with
Python, LangChain, Anthropic Claude API, DuckDuckGo search, Streamlit.
