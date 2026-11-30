# 02 — System Architecture

## 1. Architecture overview

Use a simple modular monolithic web architecture suitable for a student project and local demonstration.

```text
                  PUBLIC VISITOR
                        |
                        v
             Responsive Web Interface
             HTML + CSS + JavaScript
                        |
                 HTTP / JSON requests
                        |
                        v
                  Flask Application
       ---------------------------------------
       |          |          |               |
   Content     Search     Quiz/DSA       Assistant
   services    service     services       service
       |          |          |               |
       ---------------------------------------
                        |
                        v
                    SQLite DB
       ---------------------------------------
       | content | feedback | quiz metadata |
       | assistant demo knowledge |          |
       ---------------------------------------

Optional external AI provider:
Flask Assistant Service -> server-side API adapter -> AI provider
Only when configured with an environment variable.
```

## 2. Technology stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | HTML5 | Semantic page structure |
| Styling | CSS3 | Responsive visual design |
| Client interactions | Vanilla JavaScript | Search, language toggle, quiz, DSA interactions |
| Backend | Python Flask | Routes, APIs, validation and service coordination |
| Database | SQLite | Feedback and structured content/quiz data |
| Templates | Jinja2 | Reusable page layouts |
| Optional AI | Server-side provider adapter | AI responses when an API key is configured |
| Development | VS Code and Antigravity | Editing and AI-assisted implementation |

Do not add React, a separate Node server, Docker, cloud hosting or a complex framework unless the project owner explicitly approves it. Keep the first build understandable to a beginner.

## 3. Application layers

### Presentation layer
- Shared header, navigation and footer.
- Page templates for each module.
- CSS design tokens and responsive layouts.
- JavaScript modules for interactive controls.
- Language selection and translated interface strings.

### Application layer
- Flask routes for HTML pages.
- JSON endpoints for search, quiz data, feedback and assistant requests.
- Validation and error handling.
- Service modules for content, search, quiz, DSA and assistant logic.

### Data layer
- SQLite database.
- Database initialization and seed scripts.
- Parameterized SQL queries.
- No credentials or API keys stored in the database.

## 4. Suggested routes

### HTML routes
- `/` — Home
- `/about` — About
- `/rights` — Fundamental Rights index
- `/rights/<slug>` — Individual right/article
- `/dictionary` — Legal Dictionary
- `/dictionary/<slug>` — Term detail
- `/awareness` — Legal Awareness Library
- `/awareness/<slug>` — Topic detail
- `/legal-aid` — Legal Aid
- `/assistant` — AI Legal Assistant
- `/knowledge-hub` — Quizzes and learning
- `/search` — Search results
- `/dsa-lab` — Interactive DSA Lab
- `/contact` — Contact and Feedback
- `/disclaimer` — Disclaimer
- `/privacy` — Privacy notice

### JSON API routes
- `GET /api/search?q=...&lang=en`
- `GET /api/dictionary?lang=en`
- `GET /api/quiz/<quiz_id>?lang=en`
- `POST /api/feedback`
- `POST /api/assistant`
- `GET /api/health`

Use consistent JSON response shapes and appropriate HTTP status codes. Do not expose stack traces or secrets to the browser.

## 5. Language architecture

- Use `en` for English and `kn` for Kannada.
- Store translations as structured fields or translation dictionaries.
- Store the selected language in local storage and apply it on each page.
- Translate navigation, buttons, labels, validation messages and page content.
- Do not machine-translate legal material at runtime and present it as verified.
- If a Kannada translation has not been reviewed, label it as a draft or show the available English content with a clear notice rather than silently displaying unreliable translation.
- Keep language switching keyboard-accessible.

## 6. AI assistant architecture

The browser sends a question to Flask. Flask:
1. Validates the request and length.
2. Applies basic rate limiting or a simple session/IP-independent local demo limit where practical.
3. Uses the curated local knowledge base in demo mode.
4. If an AI provider is configured, calls it only from the server using an environment variable.
5. Applies a strict system instruction: general legal information only, cite supplied sources, do not invent laws or legal outcomes, and direct users to official assistance for case-specific matters.
6. Returns the answer, mode label and any source links.

Environment variable example:
`NYAYASETU_AI_API_KEY=...`

Never put an API key in JavaScript, HTML, a public repository or a committed `.env` file. Include `.env.example` with placeholder values only.

If no key is configured, the assistant must still work as a clearly labelled curated FAQ/demo assistant. It must not pretend to be a live generative AI model.

## 7. DSA architecture

Use JavaScript for visible interactive visualizations in the browser. Keep the data-structure implementations in small, readable modules with comments.

- Array: legal article list and array-operation demo.
- Stack: recently viewed page history (bounded stack) and stack demo.
- Queue: feedback processing demonstration; do not claim that feedback is being sent to a real authority.
- Linked List: related-topic navigation demonstration and linked-list demo.

For persistent feedback, SQLite is the source of truth. The in-memory queue is an educational processing demonstration, not a replacement for database storage.

## 8. Security and reliability

- Use Flask's debug mode only for local development.
- Validate and normalize all form input on the server.
- Use parameterized SQL queries.
- Escape user-generated content when rendering.
- Limit feedback and assistant input lengths.
- Do not collect sensitive case details.
- Add a clear notice not to enter private or confidential information.
- Keep API keys in environment variables.
- Provide friendly error pages and server-side logging without logging sensitive user text.
- Use official HTTPS sources for external legal links.
