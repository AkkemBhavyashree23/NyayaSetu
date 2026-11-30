# 04 — Feature Specifications

## Global requirements

- Public access; no account or login required.
- English and Kannada language options.
- Consistent header, footer, typography and navigation.
- Mobile, tablet and desktop layouts.
- Search and interactive elements must be keyboard accessible.
- Legal content must show sources and review dates.
- Every page must include a route back to the main navigation.
- Show a legal-information disclaimer in relevant areas.

## 1. Home

### Purpose
Introduce NyayaSetu and direct visitors to useful learning modules.

### Required elements
- Brand logo and tagline.
- Navigation: Home, About, Explore, AI Assistant, DSA Lab, Contact.
- Language selector.
- Hero section with a concise explanation.
- Prominent search field.
- Quick links to Fundamental Rights, Legal Dictionary, Legal Awareness and Legal Aid.
- Featured learning topics and quiz call-to-action.
- Footer with sources, disclaimer, privacy and contact links.

### Behaviour
- All cards navigate to the relevant module.
- Search submits a query.
- Language selection updates the interface and persists.
- Avoid fake statistics, fabricated testimonials or unsupported impact claims.

## 2. Fundamental Rights

### Purpose
Explain selected constitutional rights in accessible language.

### Initial coverage
- Article 14 — Equality before law.
- Article 15 — Prohibition of discrimination on specified grounds.
- Article 16 — Equality of opportunity in public employment.
- Article 19 — Protection of certain rights regarding freedom.
- Article 21 — Protection of life and personal liberty.
- Article 21A — Right to education.
- Article 25 — Freedom of conscience and free profession, practice and propagation of religion, subject to constitutional limits.
- Article 32 — Remedies for enforcement of Fundamental Rights.

### Each article page must include
- Article number and official heading.
- Simple explanation.
- Detailed explanation.
- Practical, clearly illustrative example.
- Important limitations or qualifications where relevant.
- Related dictionary terms.
- Source links and last-reviewed date.
- English/Kannada content where reviewed.

Do not imply that a short summary replaces the constitutional text or legal advice.

## 3. Legal Dictionary

### Purpose
Teach essential legal vocabulary before users explore laws.

### Required features
- Search by word.
- Alphabetical browsing.
- Category filters where useful.
- Term detail view.
- Simple meaning.
- More detailed legal meaning.
- Example sentence or scenario.
- Kannada equivalent/explanation where reviewed.
- Links to related topics and articles.

### Initial sample terms
Constitution, plaintiff, defendant, petitioner, respondent, FIR, bail, affidavit, jurisdiction, litigation, evidence, appeal, offence, witness, legal aid.

Definitions must be reviewed and contextualized. Similar terms must not be treated as interchangeable. For example, plaintiff and defendant are generally civil-proceeding terms, while accused is used in criminal proceedings.

## 4. Legal Awareness Library

### Initial categories
- Consumer rights.
- Women's legal rights.
- Children's rights.
- Cybercrime awareness.
- Labour rights.
- Property and tenancy awareness.
- Traffic rules and road safety.
- Basic legal procedures.

### Each topic must include
- Short overview.
- Simple view.
- Detailed view.
- Common questions.
- Practical illustrative scenario.
- Related dictionary words.
- Related Fundamental Rights or provisions where applicable.
- Official sources and review date.

Avoid sweeping claims. Laws can depend on facts, jurisdiction and amendments.

## 5. Legal Aid

### Purpose
Help visitors discover legitimate legal-aid channels.

### Required information
- What legal aid means.
- General explanation of free legal services.
- NALSA and State Legal Services Authorities.
- District Legal Services Authorities (DLSA).
- How to find the appropriate official authority.
- Eligibility information reproduced or summarized from current official sources.
- Official contact routes and links.

### Safeguards
- Do not invent phone numbers or addresses.
- Verify contact details from official sources before publishing.
- Do not automatically decide whether a visitor qualifies.
- State that the relevant authority determines eligibility.
- Do not simulate filing an application or contacting an authority.

## 6. AI Legal Assistant

### Purpose
Answer introductory legal-awareness questions and guide users to relevant NyayaSetu content.

### Required behaviour
- Chat-style interface.
- English/Kannada choice.
- Suggested example questions.
- Clear answer loading and error states.
- Display source links when available.
- Link users to related portal pages.
- Clear mode indicator: `Demo knowledge base` or `AI service connected`.

### Demo mode
If no AI API key is configured:
- Search a curated local FAQ/knowledge base.
- Return a relevant answer where possible.
- If no reliable answer is found, say that the information is not available in the current knowledge base and link to official resources.
- Do not pretend a generative AI model is running.

### Connected mode
If a provider is configured:
- Call the provider only from Flask.
- Keep the API key in an environment variable.
- Supply only curated reference material where practical.
- Require source-grounded answers.
- Do not allow the model to fabricate citations.
- Clearly identify the response as general information, not legal advice.

### Safety text
Display: “NyayaSetu provides general legal-awareness information for educational purposes. It is not a lawyer, law firm or government authority. It cannot assess your individual case or replace advice from a qualified legal professional. Please do not enter confidential or sensitive personal information.”

For urgent or case-specific matters, direct visitors to official legal-aid channels or a qualified professional.

## 7. Knowledge Hub

### Required features
- Quiz categories: Fundamental Rights, Legal Vocabulary and Everyday Legal Awareness.
- Multiple-choice questions.
- One answer selection per question.
- Submit/next flow.
- Immediate correctness feedback after submission.
- Explanation for the correct answer.
- Final score and retry option.
- Language-aware questions.
- No login required.

Scores may be kept in browser memory/local storage for convenience. Do not claim they are permanently stored in a user account.

## 8. Smart Search

### Search across
- Fundamental Rights.
- Dictionary terms.
- Legal Awareness topics.
- Legal Aid resource pages.
- Quiz topics where appropriate.

### Behaviour
- Match title, keywords and content.
- Support English and Kannada text.
- Show result title, category, short excerpt and link.
- Show a useful empty state.
- Escape or safely render query text.
- Do not send searches to an external service unless explicitly configured and disclosed.

## 9. Contact and Feedback

### Fields
- Optional name.
- Optional email.
- Feedback category.
- Message.
- Consent/notice that the visitor should not include confidential legal or personal details.

### Behaviour
- Validate input in browser and on server.
- Set sensible maximum lengths.
- Store valid feedback in SQLite.
- Show confirmation only after successful database insertion.
- Do not claim the feedback was sent to a government body or lawyer.
- Include a clear error message if saving fails.

## 10. DSA Lab

A separate technical demonstration area with interactive operations for:
- Array: insert, delete, traverse/search.
- Stack: push, pop, peek and display.
- Queue: enqueue, dequeue, front and display.
- Singly linked list: insert at beginning/end, delete by value and traverse.

Show:
- Current data structure state.
- Operation being performed.
- A short explanation.
- Time-complexity note where appropriate.
- Reset control.
- Input validation and overflow/underflow or empty-state messages where relevant.

The DSA Lab is an educational visualization. It should not expose or manipulate real user legal data.

## 11. DSA used in portal functionality

- Array: structured in-memory list of article cards or search results.
- Stack: bounded recently-viewed page history.
- Queue: demonstration of feedback processing order; actual feedback persistence remains SQLite.
- Linked list: related-topic navigation demonstration.

Document where each structure is used. Do not claim a data structure is used in production logic unless the code actually uses it.

## 12. About, Disclaimer and Privacy

### About
Explain the project purpose, intended audience, scope and educational nature.

### Disclaimer
State that content is general information, not legal advice; sources may change; visitors should consult qualified professionals or official authorities for their circumstances.

### Privacy
Explain what the feedback form collects, why it is collected, how local demo data is stored and how to avoid submitting sensitive information. Do not make unsupported claims about production-grade privacy or security.
