# GenAI Flask App — Build Your First GenAI Application

A Flask web app that talks to three IBM Watsonx.ai models (Llama, Granite, Mistral) through
LangChain, and returns **structured JSON** responses (summary, sentiment, category, recommended
next action) instead of raw text — built as part of the IBM Skills Network "Build Your First GenAI
Application The Right Way" guided project.

## What it does

- A simple chat UI (`templates/index.html` + `static/`) where you pick a model and send a message.
- `POST /generate` calls the selected model via LangChain (`ChatWatsonx`) with a model-specific
  prompt template (Llama, Granite, and Mistral each expect different special tokens).
- Responses are parsed into structured JSON with `JsonOutputParser` + a Pydantic schema
  (`AIResponse`: `summary`, `sentiment`, `category`, `action`) so the output is directly usable by
  other systems (a database, another API, etc.) instead of free-form text.

## Project structure

```
genai_flask_app/
├── app.py              # Flask app + /generate endpoint
├── config.py            # Model IDs, credentials, generation parameters
├── model.py              # Model init, prompt templates, JSON output parser
├── llm_test.py            # Standalone sanity-check script (no Flask needed)
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    ├── script.js         # NOT included here — see note below
    └── styles.css        # NOT included here — see note below
```

> **Note on `static/script.js` and `static/styles.css`:** these were pulled from a GitHub Gist via
> `wget` inside the Skills Network Cloud IDE and aren't reproduced in this bundle. If you still have
> access to your Cloud IDE workspace, open `static/script.js` and `static/styles.css` there, copy
> their contents, and paste them into the matching files here before pushing to GitHub. Otherwise
> re-run the two `wget` commands from the lab instructions inside a fresh Cloud IDE / any machine
> with internet access, then copy the downloaded files in.

## Setup

```bash
python3.11 -m venv venv
source venv/bin/activate       # on Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Configuration

`config.py` points at IBM's `skills-network` sandbox Watsonx.ai project, which works out of the box
inside the IBM Skills Network Cloud IDE (no API key needed there). To run this **outside** that
environment, you'll need your own Watsonx.ai project and API key:

```python
CREDENTIALS = {
    "url": "https://us-south.ml.cloud.ibm.com",
    "project_id": "<YOUR_PROJECT_ID>",
}
```

and pass an `api_key` when initializing the model in `model.py`.

> **Model availability changes over time.** The `skills-network` sandbox only supports a rotating
> subset of models. If you get a `Model 'X' is not supported for this environment` error, the error
> message itself lists the currently supported model IDs — swap the relevant `*_MODEL_ID` in
> `config.py` for one of those.

## Run

Quick sanity check (no web server, just prints all three model responses to the terminal):

```bash
python llm_test.py
```

Run the full web app:

```bash
python app.py
```

Then open the app in your browser (default: `http://localhost:5000`).

## Key things I learned / debugged building this

- **`PromptTemplate.input_variables` must exactly match every `{placeholder}` in the template
  string.** If you pass an extra key to `.invoke()` (like `format_prompt`) that isn't declared in
  both the template text *and* `input_variables`, it silently never reaches the model.
- **`ChatWatsonx` / `.invoke()` returns an `AIMessage` object**, not a dict or plain string — use
  `.content` to get the text, and never try to mutate it like a dict (`result['key'] = ...` throws
  `TypeError`).
- Once `JsonOutputParser` is added to the chain (`template | model | json_parser`), the chain's
  output *is* already a plain `dict` — no `.content` needed at that point.
- Llama models can spontaneously emit tool-call syntax (`<|python_start|>...<|python_end|>`) for
  questions that sound like they need external info, even with no tools wired up. Adding
  `"Do not attempt to call any tools or functions"` to the system prompt stops this.
- Each model family expects different special tokens to structure system/user/assistant turns
  (Llama: `<|start_header_id|>`..., Granite: `<|system|>`..., Mistral: `[INST]`...) — using the
  wrong format (or none at all) gives noticeably worse / off-topic answers.

## License

The original lab content this project is based on is licensed under Apache 2.0 by IBM Skills
Network. This repository contains only my own implementation code.
