# NyayaSetu — Project Blueprint

**Project:** NyayaSetu — Legal Aid & Rights Awareness Portal  
**Tagline:** Bridging the gap between citizens and legal awareness.  
**Version:** 1.0 — Development blueprint  
**Primary audience:** General public  
**Languages:** English and Kannada  
**Visual identity:** Traditional Indian identity blended with modern technology

## What this package contains

1. `01_Project_Overview.md` — purpose, problem, objectives, scope and users.
2. `02_System_Architecture.md` — architecture, components, data flow and technical choices.
3. `03_Folder_Structure.md` — required application directory and file responsibilities.
4. `04_Feature_Specifications.md` — detailed requirements for every website module.
5. `05_Database_Design.md` — SQLite tables, fields and relationships.
6. `06_UI_UX_Guidelines.md` — visual system, accessibility and responsive behaviour.
7. `07_DSA_Implementation.md` — DSA integrations and the interactive DSA Lab.
8. `08_Testing_and_Safety.md` — testing, legal-information safeguards, privacy and acceptance criteria.
9. `09_ANTIGRAVITY_MASTER_PROMPT.md` — copy-ready instructions for Antigravity.
10. `10_Demo_Runbook.md` — how to run and demonstrate the application.

## Important development rule

Build a working, honest MVP first. Do not pretend that a feature is connected to a real AI service, legal authority, live government database, email service or external case-management system unless it actually is.

For a demonstration build:
- Use verified, curated sample content with source links and review dates.
- Make the AI Assistant work in a clearly labelled demo/knowledge-base mode if no API key is configured.
- Never invent legal citations, helpline numbers, eligibility decisions or legal outcomes.
- Clearly label sample data and simulated workflows.
- Do not collect sensitive personal case details.

## Recommended build order

1. Inspect the existing workspace and preserve any useful work.
2. Create the folder structure and Flask application.
3. Build the shared layout, navigation and responsive design.
4. Add bilingual content and language switching.
5. Build the Legal Dictionary, Fundamental Rights and Legal Awareness modules.
6. Add Legal Aid, Knowledge Hub, Smart Search and Feedback.
7. Add DSA integrations and DSA Lab.
8. Add the AI Assistant in demo mode, then optional API integration.
9. Test all routes, controls, translations and mobile layouts.
10. Prepare a reliable local demo.

## How to use this package

Extract this ZIP. Open the extracted folder in VS Code or Antigravity. Give Antigravity the complete contents of `09_ANTIGRAVITY_MASTER_PROMPT.md` and tell it to read the other Markdown files before changing or creating code.

Ask it to implement in stages, run the application, test it and report any incomplete items. Do not ask it to generate everything in one uncontrolled step.
