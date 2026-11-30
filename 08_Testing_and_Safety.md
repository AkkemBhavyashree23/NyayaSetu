# 08 — Testing, Legal Accuracy and Safety

## 1. Functional test checklist

### Navigation and layout
- Home loads.
- Every navigation link works.
- Nested pages have breadcrumbs or a clear back route.
- Footer links work.
- No broken images or missing templates.

### Bilingual behaviour
- English selection displays English interface/content.
- Kannada selection displays reviewed Kannada content.
- Selection persists while navigating.
- No clipped Kannada glyphs.
- Missing translations are identified honestly.

### Legal Dictionary
- Search returns relevant terms.
- Alphabetic browsing works.
- Term detail opens.
- Related topic links work.
- Empty search displays a useful message.

### Fundamental Rights and Awareness
- All configured items open.
- Simple and detailed views switch correctly.
- Sources and review dates are visible.
- Examples are labelled illustrative.
- Related terms link to the dictionary.

### Legal Aid
- Official links open correctly.
- No invented phone numbers or addresses.
- Eligibility is described as general information.
- No simulated application submission is presented as real.

### AI Assistant
- Demo mode is visibly labelled when no API key exists.
- Unknown questions receive a safe fallback.
- It does not invent citations or guarantee outcomes.
- It advises users not to submit confidential information.
- API keys are not present in frontend files.
- API errors are handled gracefully.

### Knowledge Hub
- Questions and options load.
- Only one option can be selected per question.
- Score is calculated correctly.
- Explanations appear.
- Retry works.
- Kannada questions are displayed only when reviewed translations exist.

### Smart Search
- Search matches titles, terms and relevant content.
- Empty query is handled.
- No-results state works.
- Search input is safely rendered.

### Feedback
- Required fields are validated.
- Maximum lengths are enforced server-side.
- Successful insertion produces confirmation.
- Database failure produces an honest error.
- No sensitive case details are requested.

### DSA Lab
- Array insert/delete/search/traverse works.
- Stack push/pop/peek works.
- Queue enqueue/dequeue/front works.
- Linked-list insertion/deletion/traversal works.
- Empty and invalid states are handled.
- Reset works.

### Responsive/accessibility
- Test at mobile, tablet and laptop widths.
- Keyboard navigation works.
- Focus states are visible.
- Form labels are present.
- Colour contrast is reasonable.
- No horizontal overflow.

## 2. Legal-information safeguards

NyayaSetu is an educational project, not a law firm, legal service provider or government portal.

- Prefer primary and official sources, including India Code, the Constitution of India and official legal-services authorities.
- Record source title, official URL, jurisdiction and date reviewed.
- Check whether a law has been amended or replaced before describing it as current.
- Distinguish constitutional text, legislation, rules, official guidance and general explanation.
- Do not invent section numbers, article text, judgments, contact information or helplines.
- Avoid definitive conclusions about an individual's legal position.
- Where a question depends on facts, say that a qualified professional or appropriate authority should be consulted.
- Mark unverified content as draft and do not present it as reviewed.
- Keep a visible disclaimer.

## 3. Privacy and security

- No login is required.
- Do not ask visitors for case histories, identity documents, addresses or sensitive personal information.
- Feedback name and email should be optional unless a clearly justified requirement is added.
- Explain what feedback is stored and where.
- Do not log full assistant prompts or feedback messages unnecessarily.
- Use parameterized database queries.
- Escape user-supplied text.
- Keep secrets in environment variables.
- Do not commit `.env`, database files or personal data.
- Add request length limits and basic abuse protection.

## 4. Acceptance criteria for mentor demonstration

The project is ready for a basic demonstration when:
1. The application starts using the README instructions.
2. Home page has the agreed traditional-modern design.
3. Visitors can navigate all core modules.
4. Dictionary works with sample terms.
5. Rights and awareness pages show simple and detailed views.
6. English/Kannada interface switching works for implemented translations.
7. Quiz interaction and scoring work.
8. Search works across seeded content.
9. Legal Aid page contains verified official links.
10. AI Assistant works in labelled demo mode, even without an API key.
11. DSA Lab demonstrates all four structures.
12. Feedback validation and local storage work.
13. Disclaimer and privacy notice are accessible.
14. No major console errors or broken links remain.

If an advanced feature is incomplete, label it as a future enhancement instead of pretending it works.
