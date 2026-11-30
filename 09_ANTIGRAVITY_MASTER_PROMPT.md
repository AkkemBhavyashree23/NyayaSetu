# 09 — Antigravity Master Development Prompt

You are the AI development agent working on **NyayaSetu**, a bilingual Legal Aid & Rights Awareness Portal for a student community project.

## Your first task: read the specifications

Before writing or changing code, read these project documents fully:

- `01_Project_Overview.md`
- `02_System_Architecture.md`
- `03_Folder_Structure.md`
- `04_Feature_Specifications.md`
- `05_Database_Design.md`
- `06_UI_UX_Guidelines.md`
- `07_DSA_Implementation.md`
- `08_Testing_and_Safety.md`

Treat those documents as the source of truth. If two documents appear inconsistent, point out the conflict and choose the safer, simpler implementation only after explaining it.

## Project goal

Build a working, polished, responsive local web application called **NyayaSetu**.

Tagline: **Bridging the gap between citizens and legal awareness.**

The design must combine traditional Indian visual identity with modern technology:
- Deep maroon `#702B38`
- Burgundy `#4D1E29`
- Warm cream `#F5EBDD`
- Ivory `#FFFCF6`
- Muted gold `#C69A45`
- Charcoal `#292522`

Use gold sparingly. Keep the interface elegant, readable and professional, not overly ornate. Do not use religious imagery. Use a simple bridge/open-book/justice-inspired identity if creating a logo.

## Technical constraints

- Frontend: HTML, CSS and vanilla JavaScript.
- Backend: Python Flask.
- Database: SQLite.
- Templates: Jinja2.
- No React, Node backend or unnecessary frameworks.
- No login or registration.
- No paid API dependency for the basic local demonstration.
- Keep code modular and beginner-readable.
- Add comments to explain important logic.
- Do not put the entire application into one file.
- Use the folder structure in `03_Folder_Structure.md`.

## Required modules

Build:
1. Home
2. Fundamental Rights
3. Legal Dictionary
4. Legal Awareness Library
5. Legal Aid
6. AI Legal Assistant
7. Knowledge Hub
8. Smart Search
9. Contact and Feedback
10. DSA Lab

The DSA Lab is an additional technical demonstration page.

## Essential feature behaviour

### Bilingual
Implement English and Kannada language selection. Persist the selected language. Translate navigation and all available reviewed content. Never present unreviewed machine-generated legal translations as verified.

### Dictionary
Provide searchable and alphabetically browsable legal terms. Each term needs a simple meaning, detailed meaning, example and related links. Include English and Kannada where reviewed.

### Legal content
Fundamental Rights and awareness topics must offer simple and detailed views. Include source links and review dates. Use sample content responsibly and do not invent legal citations.

### Legal Aid
Explain legal-aid pathways and link to official institutions. Do not invent phone numbers or decide eligibility automatically.

### AI Assistant
Make the chat interface work without a paid API using a curated local FAQ/knowledge base. Clearly label this as **Demo knowledge base**. If an API key is configured through a server-side environment variable, allow an optional provider adapter and label the mode **AI service connected**. Never expose secrets in frontend code. Do not claim demo mode is a live AI model.

The assistant must provide general legal information only, cite supplied sources where possible, admit when it does not know, avoid definitive case-specific advice, and warn visitors not to enter confidential personal information.

### Knowledge Hub
Provide multiple-choice quizzes, one answer per question, instant feedback, explanations, final score and retry.

### Smart Search
Search local seeded content, dictionary terms and topics. Support English and Kannada strings. Include useful empty and no-results states.

### Feedback
Validate on client and server. Store feedback in SQLite. Show success only after successful insertion. Make name and email optional. Warn visitors not to include confidential case details.

### DSA integration
Use an array/list for article/search-result collections, a bounded stack for recently viewed pages, a queue as an educational FIFO feedback-processing demonstration, and a linked-list demonstration for related-topic traversal. Do not claim a simulated queue sends feedback to an authority.

### DSA Lab
Provide interactive Array, Stack, Queue and Singly Linked List operations with visible state, explanations, validation, reset controls and complexity notes. Implement readable Python versions in the `dsa/` folder and browser interactions in `static/js/dsa-lab.js`.

## Development workflow — follow this sequence

### Stage 0: Workspace inspection
- Inspect the current workspace.
- Do not delete or overwrite existing files without checking them.
- If a partial NyayaSetu project already exists, preserve useful code and explain any proposed changes.
- Confirm the documentation files are present.

### Stage 1: Skeleton
- Create the required folder structure.
- Create Flask app factory or a clean app setup.
- Add blueprints and shared base template.
- Add requirements, `.gitignore` and `.env.example`.
- Add a health route.
- Verify the server starts.

### Stage 2: Design system and navigation
- Implement the agreed palette and responsive design.
- Create a shared header, mobile navigation and footer.
- Ensure all navigation items lead to real pages.
- Add a simple logo or text-based brand mark.

### Stage 3: Content and bilingual support
- Add structured JSON seed content.
- Implement language switching.
- Build Fundamental Rights, Dictionary and Awareness pages.
- Add simple/detailed view controls.
- Add source and review metadata.

### Stage 4: Legal Aid and learning
- Build Legal Aid information page with verified official URLs.
- Build quiz categories, question flow, scoring, explanations and retry.
- Build Smart Search.

### Stage 5: Feedback and DSA
- Initialize SQLite.
- Build and test feedback persistence.
- Implement the four DSA structures.
- Build the DSA Lab visual interface.
- Add tests.

### Stage 6: Assistant
- Build curated demo knowledge-base assistant.
- Add clear mode indicator and safety notice.
- Add optional server-side AI adapter only if a provider is configured.
- Do not block the basic app if no API key exists.

### Stage 7: Test and polish
- Run the app.
- Run automated tests.
- Fix import errors, broken links, JavaScript errors and responsive issues.
- Verify all visible buttons and forms.
- Verify bilingual switching.
- Check that no secrets are exposed.
- Prepare a concise run guide.

## Working style

- Work in small stages.
- Before each stage, briefly state what you intend to create.
- After each stage, summarize files changed and tests run.
- Do not ask the user to make decisions already settled in the documents.
- If a genuinely essential decision is missing, ask one concise question.
- Do not claim a test passed unless you ran it.
- If you cannot verify a legal fact or official link, leave it clearly marked for review rather than inventing it.
- Prefer a functional, polished MVP over unfinished advanced features.

## Final deliverables

At completion, provide:
1. Working source code in the workspace.
2. `README.md` with setup and run instructions.
3. `.env.example` with placeholders only.
4. Database initialization instructions.
5. Tests and their actual results.
6. A list of completed features.
7. A list of incomplete/future features.
8. A short mentor-demo walkthrough.

Begin with **Stage 0: inspect the workspace and read the project documentation**. Do not start by generating random pages.
