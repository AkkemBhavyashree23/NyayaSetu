# 03 — Required Folder Structure

Create the following application folder inside the extracted project workspace.

```text
NyayaSetu/
│
├── app.py
├── config.py
├── requirements.txt
├── README.md
├── .env.example
├── .gitignore
│
├── instance/
│   └── .gitkeep
│
├── database/
│   ├── __init__.py
│   ├── db.py
│   ├── schema.sql
│   └── seed_data.py
│
├── routes/
│   ├── __init__.py
│   ├── main_routes.py
│   ├── content_routes.py
│   ├── api_routes.py
│   └── assistant_routes.py
│
├── services/
│   ├── __init__.py
│   ├── content_service.py
│   ├── search_service.py
│   ├── quiz_service.py
│   ├── feedback_service.py
│   └── assistant_service.py
│
├── data/
│   ├── rights.json
│   ├── dictionary.json
│   ├── awareness_topics.json
│   ├── quizzes.json
│   └── translations.json
│
├── templates/
│   ├── base.html
│   ├── index.html
│   ├── about.html
│   ├── rights.html
│   ├── right_detail.html
│   ├── dictionary.html
│   ├── term_detail.html
│   ├── awareness.html
│   ├── awareness_detail.html
│   ├── legal_aid.html
│   ├── assistant.html
│   ├── knowledge_hub.html
│   ├── search_results.html
│   ├── dsa_lab.html
│   ├── contact.html
│   ├── disclaimer.html
│   └── privacy.html
│
├── static/
│   ├── css/
│   │   ├── style.css
│   │   ├── components.css
│   │   └── responsive.css
│   ├── js/
│   │   ├── main.js
│   │   ├── language.js
│   │   ├── search.js
│   │   ├── dictionary.js
│   │   ├── quiz.js
│   │   ├── assistant.js
│   │   ├── dsa-lab.js
│   │   └── feedback.js
│   └── images/
│       ├── logo.svg
│       └── README.md
│
├── dsa/
│   ├── __init__.py
│   ├── array_demo.py
│   ├── stack.py
│   ├── queue.py
│   └── linked_list.py
│
└── tests/
    ├── __init__.py
    ├── test_routes.py
    ├── test_search.py
    ├── test_quiz.py
    ├── test_feedback.py
    └── test_dsa.py
```

## File responsibilities

### Root
- `app.py`: creates the Flask app, registers blueprints and starts local development server.
- `config.py`: configuration and database path.
- `requirements.txt`: Python dependencies.
- `.env.example`: names of optional environment variables with placeholders only.
- `.gitignore`: excludes virtual environments, local database, `.env`, cache and generated files.

### database
- `db.py`: connection helper and database initialization.
- `schema.sql`: table definitions.
- `seed_data.py`: inserts safe sample quiz and content metadata where appropriate.

### routes
Keep route handlers short. Delegate business logic to `services/`.

### services
Contains search, content retrieval, quiz scoring, feedback validation and assistant behaviour.

### data
Curated bilingual content in JSON. Each legal item should include source title, official URL, jurisdiction, review date and content status.

### templates and static
Shared Jinja layout and separate CSS/JavaScript files. Avoid putting all code into one giant HTML file.

### dsa
Readable implementations with comments and basic tests. The browser DSA Lab may use JavaScript versions for interactive visualization.

### tests
Automated tests for core routes and operations.

## Implementation rules
- Create all `__init__.py` files required for imports.
- Use Flask blueprints for route groups.
- Use `url_for()` for internal links.
- Use `render_template()` and Jinja template inheritance.
- Keep content separate from presentation.
- Do not create empty-looking buttons. Every visible control must work or be clearly marked as a future feature.
- Do not overwrite an existing workspace before inspecting it.
