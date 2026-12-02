# Contributing to AI Web Scraper

AI Web Scraper is a Streamlit app that loads a page with Selenium, strips it to text with BeautifulSoup, and asks a local Llama 3.1 model (via LangChain and Ollama) to extract what you describe in plain English. There are no site-specific selectors; the parsing is prompt-driven.

## What contributions are welcome

- Bug fixes in `scrape.py`, `parse.py` or `main.py`.
- Better error handling, for example a clear message when ChromeDriver or Ollama is missing, or when a URL fails to load.
- Improvements to the text cleaning step in `clean_body_content`.
- Setup and README fixes, including notes for Windows or Linux.
- Reports of sites where the pipeline fails, with the URL and prompt you used.

Open an issue first for:

- Changing the default model (`llama3.1`), the prompt template in `parse.py`, or the 6000-character chunk size.
- Adding a hosted LLM provider or any API key. The project is built around a local model.
- New dependencies or a large restructure of the three modules.

## Setup

From the README:

```bash
git clone https://github.com/Pushkal-Gupta/Web-Scraper-AI.git
cd Web-Scraper-AI
python -m venv .env
source .env/bin/activate    # macOS / Linux
pip install -r requirements.txt
ollama pull llama3.1
```

You also need:

- Chrome and a matching ChromeDriver from https://googlechromelabs.github.io/chrome-for-testing/#stable. `scrape.py` expects the binary at `./chromedriver` in the repository root.
- Ollama from https://ollama.com/download, running locally.

Then run the app:

```bash
streamlit run main.py
```

## Checking a change

There are no automated tests. Check a change by hand:

1. Make sure the files still compile: `python -m py_compile main.py scrape.py parse.py`.
2. Run `streamlit run main.py`, enter a URL, click "Scrape Site", and check the text in "View DOM Content".
3. Enter a prompt, click "Parse Content", and check the output. Try at least one page long enough to be split into several chunks.

In the pull request, say which URL and prompt you tested with. LLM output varies between runs, so describe what you saw rather than claiming an exact result.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the pull request small and focused on one thing.
3. In the description, say what changed and how you checked it. Link the issue if there is one.

Repository rules:

- Do not commit `chromedriver`, your virtual environment (`.env/`), `.env` files with secrets, or `__pycache__/`.
- Add any new dependency to `requirements.txt` in the same pull request.
- Keep the LLM local. Do not add code that sends page content to a remote service by default.
- Only scrape sites in line with their terms and robots rules. Do not add features aimed at getting around site protections.

## Reporting bugs

Open an issue with:

- Your OS, Python version, Chrome and ChromeDriver versions, and Ollama version.
- The URL and the prompt you used.
- What happened, what you expected, and the full traceback from the terminal running Streamlit.

## License

By contributing, you agree that your contributions will be licensed under the same license as
this project (see [LICENSE](LICENSE)).
