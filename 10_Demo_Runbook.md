# 10 — Local Run and Mentor Demo Runbook

## 1. Prerequisites

- VS Code or Antigravity.
- Python 3 installed.
- A terminal.
- Internet access only if installing packages or opening official external resources.

Check Python:
```bash
python --version
```
On some Windows installations, use:
```bash
py --version
```

## 2. Create a virtual environment

From the `NyayaSetu` application folder:

Windows:
```bash
py -m venv venv
venv\Scripts\activate
```

macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

## 3. Install dependencies

```bash
pip install -r requirements.txt
```

## 4. Configure environment

Copy `.env.example` to `.env` if the app requires it. Keep `.env` private and never upload it to a public repository. The local demo should run without an AI API key.

## 5. Initialize the database

Follow the exact command documented in the generated application README. The developer agent should provide a safe initialization command and must not silently delete an existing database.

## 6. Run the application

A typical Flask development command is:
```bash
python app.py
```

Open the local URL printed in the terminal, commonly:
`http://127.0.0.1:5000`

Use Flask debug mode only for local development.

## 7. Suggested mentor demonstration sequence

1. **Introduction:** Explain NyayaSetu's purpose and the problem it addresses.
2. **Home:** Show the design, navigation and quick links.
3. **Language:** Switch between English and Kannada.
4. **Legal Dictionary:** Search a term such as “jurisdiction” and explain the simple and detailed meanings.
5. **Fundamental Rights:** Open Article 21 and compare simple and detailed views.
6. **Legal Awareness:** Open one everyday legal topic and show examples and sources.
7. **Legal Aid:** Show how the portal directs people to official legal-aid institutions.
8. **Knowledge Hub:** Attempt a quiz and show score/explanation.
9. **AI Assistant:** Ask a basic question and point out whether it is using the demo knowledge base or connected AI.
10. **DSA Lab:** Demonstrate array, stack, queue and linked-list operations.
11. **Feedback:** Submit harmless sample feedback and show the success response.
12. **Conclusion:** Explain current scope, limitations and future improvements.

## 8. Suggested project explanation

“NyayaSetu is a bilingual legal aid and rights-awareness portal designed to make introductory legal information easier for the general public to understand. It includes a legal dictionary, Fundamental Rights explanations, everyday legal-awareness topics, official legal-aid resources, quizzes, smart search and an AI-assisted information interface. We have also incorporated arrays, stacks, queues and linked lists into selected application demonstrations and a separate interactive DSA Lab. The platform is educational and directs users to official resources rather than replacing professional legal advice.”

## 9. Demo precautions

- Test the local server before the mentor meeting.
- Keep the laptop charger available.
- Open the homepage before presenting.
- Avoid relying on live AI API access; verify demo mode works offline.
- Do not submit real personal or legal information in the feedback form or assistant.
- Do not claim unfinished integrations are complete.
- Keep a backup copy of the project folder.
