# TechTutor-Chatbot

A beginner-friendly engineering tutor powered by your own locally installed Ollama model. Your chats and preferences are stored in a local SQLite database; prompts are sent to Ollama on your computer, not to a paid AI service.

## Architecture

```text
Your browser (HTML, CSS, JavaScript)
        |  HTTP / JSON
        v
Flask app (app.py, backend/routes.py)
        |                         |
        v                         v
SQLite (local chat history)    Ollama (localhost:11434)
                                  |
                                  v
                       qwen2.5:latest
```

## Folder structure

```text
Chatbot/
├── app.py                  # Flask application entry point
├── backend/
│   ├── __init__.py         # App factory and API registration
│   ├── config.py           # Environment-based settings
│   ├── database.py         # SQLite setup and preferences
│   └── routes.py           # Chat, history, settings, and Ollama API
├── instance/               # Created on first run; local SQLite database
├── static/
│   ├── app.js              # Chat interface and API client
│   └── styles.css          # Responsive light and dark themes
├── templates/
│   └── index.html          # Chat interface
├── tests/
│   └── test_app.py         # API tests with Ollama mocked
├── .env.example            # Example local Ollama settings
├── .gitignore
├── README.md
└── requirements.txt
```

## 1. Install Python dependencies (Windows)

Open PowerShell in the project folder:

```powershell
cd D:\Chatbot
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
```

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` in that terminal, then activate again.

## 2. Start Ollama and choose your model

Install Ollama for Windows from [ollama.com/download](https://ollama.com/download). Start the Ollama application from the Start menu. Its local API normally listens on `http://localhost:11434`.

Check installed models in PowerShell:

```powershell
ollama list
```

**Recommended default: `qwen2.5:latest`.** Ollama lists it at about 4.7 GB with a 32K context window; it fits a 16 GB laptop and provides strong coding and math capabilities. It is already installed here, along with `qwen3:4b`, `llama3.2:latest`, and `nomic-embed-text:latest`. Real local smoke checks produced concise student-facing answers with Qwen2.5 and Llama 3.2. No model is downloaded or removed by the application. If Qwen2.5 is missing on another machine, install it with:

```powershell
ollama pull qwen2.5:latest
```

Qwen3 4B is newer and also installed, but this machine's Ollama 0.40.26 returned its internal planning as normal answer text despite `think: false`; it is not the default until Ollama is upgraded and retested. Only installed models are offered in the model selector. Set `OLLAMA_MODEL` in `.env` to choose the default. The application remembers the model selected in Settings; if an older model is already saved in chat preferences, select Qwen2.5 in the UI once to change it. Other settings are `OLLAMA_URL`, `OLLAMA_TIMEOUT_SECONDS`, `OLLAMA_NUM_CTX`, `OLLAMA_NUM_PREDICT`, and `OLLAMA_KEEP_ALIVE`. The URL can point to another compatible Ollama server; keep that server on a trusted network.

## 3. Run the application

With the virtual environment active and Ollama running, start Flask:

```powershell
python app.py
```

Open **http://127.0.0.1:5000** in your browser. Keep the terminal open while using the application; press Ctrl+C there to stop it.

## 4. Try these questions

Choose a subject and ask the matching question:

- **AI/ML:** "Explain the difference between machine learning and deep learning with a simple example."
- **Web Development:** "Create a tiny Flask API and show me how to test its route."
- **UML:** "Create a PlantUML class diagram for a library with books and members, and explain the relationships."
- **Programming:** "Show me how a Python for-loop works, line by line, with its output."
- **Career Guidance:** "Give me a beginner-friendly two-week plan to prepare for a Python internship interview."
- Ask for practice: "Quiz me on SQL joins one question at a time, and explain the answer."
- Ask for a project: "Suggest a small web development project with steps and test cases."

Select a learning level before sending a prompt. Use **Enter** to send and **Shift+Enter** to add a line. Code blocks include syntax coloring and a copy button.

## What is included

- Flask JSON APIs connect the responsive browser UI directly to the locally installed model. No placeholder or fabricated model answers are shown.
- Answers stream into the chat as Ollama generates them. Completed answers are saved to SQLite; interrupted/failed streams do not save partial assistant answers.
- Subject buttons, beginner/intermediate/advanced levels, and an installed chat-model selector steer the tutor's answers. Embedding-only models such as `nomic-embed-text` are excluded from chat choices.
- Prompt guidance encourages step-by-step programming explanations and one-question-at-a-time quizzes.
- SQLite retains conversations, messages, and model/theme/level preferences between visits. Start a new conversation without losing earlier chats; use **Clear all conversations** to remove them.
- Light/dark appearance and mobile-friendly layout.
- Select files of any extension from your device; the picker does not filter folders by file type. Up to five text-based files (256 KB total) can be attached. PDFs, Word documents, spreadsheets, images, archives, and other binary files are not readable yet and will show an unsupported-file message. Attachment contents are sent to your local Ollama model as context and are not saved in chat history. Prompt context is capped at 24,000 characters, including the system prompt and recent conversation.
- User messages are limited to 8,000 characters; the request body has a 2 MB cap. SQL values are parameterized, and user-submitted code is never executed.
- Model connection, timeout, and API errors are shown in the interface. If Ollama fails while answering, the student's prompt remains in history, but no invented assistant answer is saved.

## Run tests

```powershell
python -m unittest discover -s tests -v
```

## Troubleshooting

| Problem | What to try |
| --- | --- |
| `ollama` is not recognized | Install Ollama for Windows, close and reopen PowerShell, then run `ollama list`. |
| "Cannot connect to Ollama" | Start the Ollama desktop app, or run `ollama serve` in another terminal. Confirm the URL in `.env`. |
| No models appear | Run `ollama list`; install one with `ollama pull qwen2.5:latest`, then refresh the page. |
| A model is unavailable | Select one listed in the model selector. Model names must exactly match `ollama list`, including tags such as `:latest`. |
| PowerShell won't activate `.venv` | Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then activate again. |
| Python can't import Flask or requests | Activate `.venv` and run `pip install -r requirements.txt`. |
| Answers take a while | The first model load can be slow. Answers stream while generating. Adjust `OLLAMA_NUM_CTX`, `OLLAMA_NUM_PREDICT`, `OLLAMA_KEEP_ALIVE`, or `OLLAMA_TIMEOUT_SECONDS` in `.env` and restart Flask. Smaller models may respond faster. |
| Port 5000 is busy | Stop the other app using that port, or change the port at the bottom of `app.py` and open the matching address. |

## Architecture and safety notes

Flask serves the HTML interface and `/api` endpoints. The API discovers installed models using Ollama's `/api/tags` endpoint and generates responses using `/api/chat`. SQLite foreign keys cascade conversation deletions to their messages. Model settings are server-side configuration; don't publish your `.env` file or expose Ollama to the public internet. This starter application is intended for use on your local machine.

The chat stream uses newline-delimited JSON. The non-streaming JSON response remains available for API clients that omit `"stream": true`. The app uses an 8,192-token context setting, a 768-token output limit, and a five-minute keep-alive by default. These Ollama options can be adjusted through `.env`.

## Future improvements

- Add opt-in account access controls if the app is deployed beyond one trusted computer.
- Add searchable, exportable chat history and user-managed study plans.
- Add diagram rendering with an explicitly configured, trusted PlantUML renderer.
- Add accessibility audits and expanded browser-based end-to-end tests.
