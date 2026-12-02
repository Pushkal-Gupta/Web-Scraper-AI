# AGENTS.md

## Project

Prompt-driven web data extraction. Streamlit UI -> Selenium loads the page -> BeautifulSoup extracts `<body>`, drops `script`/`style`, keeps text -> text is split into 6000-character chunks -> each chunk goes to a local Llama 3.1 through LangChain + Ollama -> results are joined. Core idea: no site-specific CSS/XPath selectors, and the LLM sees cleaned text, never raw HTML.

## Setup

```bash
python -m venv .env
source .env/bin/activate
pip install -r requirements.txt
ollama pull llama3.1
```

External: Chrome plus a matching ChromeDriver at `./chromedriver` (path hard-coded in `scrape.py`), and a running Ollama server.

## Commands

```bash
streamlit run main.py                         # run the app
python -m py_compile main.py scrape.py parse.py   # syntax check
```

No tests, linter config or build step.

## Layout

- `main.py`: Streamlit UI; "Scrape Site" stores cleaned text in `st.session_state.dom_content`; "Parse Content" chunks and parses it.
- `scrape.py`: `scrape_website`, `extract_body_content`, `clean_body_content`, `split_dom_content(max_length=6000)`.
- `parse.py`: prompt template, `OllamaLLM(model="llama3.1")`, `parse_with_ollama(dom_chunks, parse_desciption)`.
- `requirements.txt`: unpinned dependencies.
- `images/`: screenshots used by the README.

## Conventions

- Python with 2-space indentation in function bodies across all three modules. Match it.
- snake_case functions; short `#` comments above each step.
- Dependencies are unpinned in `requirements.txt`; add any new one there.
- The prompt template's placeholders are `{dom_content}` and `{parse_description}`; keep them in step with the `chain.invoke` dict.

## Rules / don't

- Keep the model local (Ollama). Do not add hosted LLM calls, API keys or telemetry.
- Do not send raw HTML to the LLM; it gets cleaned text only.
- Do not commit `chromedriver`, `.env/` (the virtual environment), secrets, or `__pycache__/`.
- Changes to the prompt template, model name or chunk size change output quality; only make them when the task asks.
- Do not add features for bypassing site protections (CAPTCHAs, rate limits, login walls).

## Before you finish

```bash
python -m py_compile main.py scrape.py parse.py
streamlit run main.py
```

In the app: scrape a real URL, check "View DOM Content", then parse with a prompt and check the output. If Chrome or Ollama is not available in your environment, say so instead of claiming the app was tested.
