# 01 — Project Overview

## 1. Project identity

- **Name:** NyayaSetu
- **Meaning:** A bridge between citizens and legal awareness.
- **Tagline:** Bridging the gap between citizens and legal awareness.
- **Project type:** Bilingual legal aid and rights awareness web portal.
- **Target users:** General public, especially people who need approachable explanations of basic legal concepts.
- **Languages:** English and Kannada.
- **Access model:** Public access; no login or registration required.

## 2. Problem statement

Many people find legal information difficult to access and understand because legal language can be unfamiliar, information may be scattered across different sources, and people may not know where to find legitimate legal-aid assistance. People who are more comfortable in Kannada may also face language barriers when using English-first resources.

NyayaSetu aims to make introductory legal information easier to discover and understand through a structured bilingual portal, a beginner-friendly legal dictionary, simple and detailed explanations, learning activities and links to official legal-aid resources.

## 3. Proposed solution

NyayaSetu provides a central educational platform where visitors can:
- Learn selected Fundamental Rights and constitutional provisions.
- Understand common legal vocabulary before reading legal material.
- Explore everyday legal-awareness topics.
- Find information about official legal-aid institutions and routes to assistance.
- Ask basic legal-awareness questions through a carefully bounded assistant.
- Test their understanding through quizzes.
- Search across the portal.
- Use English or Kannada.
- Explore how selected data structures support parts of the application through a DSA Lab.

## 4. Objectives

1. Improve access to introductory legal-awareness information.
2. Explain legal terms in plain language with examples.
3. Present selected legal topics in both simple and detailed formats.
4. Support English and Kannada navigation and content.
5. Direct visitors to authoritative legal and legal-aid sources.
6. Encourage learning through quizzes and interactive activities.
7. Demonstrate practical applications of arrays, stacks, queues and linked lists.
8. Provide an approachable, responsive interface that does not require an account.

## 5. Scope

### Included in the MVP
- Home and About sections.
- Fundamental Rights learning pages.
- Legal Dictionary with search, alphabetic browsing and examples.
- Legal Awareness Library.
- Legal Aid information and official resource links.
- AI Legal Assistant with a curated demo knowledge base and optional API adapter.
- Knowledge Hub with quizzes, explanations and scores.
- Smart Search across local portal content.
- English/Kannada language switching.
- Contact and feedback form.
- DSA concepts integrated into user-facing functionality where appropriate.
- Separate interactive DSA Lab.
- SQLite persistence for feedback and content metadata where appropriate.
- Legal disclaimer, source references and content review dates.

### Not included in the initial MVP
- Personalized legal advice or representation.
- Filing cases, complaints or petitions on behalf of visitors.
- Access to court case-management systems.
- Live legal-status tracking.
- Automated legal-aid eligibility decisions.
- Collection or storage of detailed personal legal case histories.
- User accounts, authentication or profiles.
- Claims that an AI answer is an official legal determination.

## 6. Main modules

1. Home
2. Fundamental Rights
3. Legal Dictionary
4. Legal Awareness Library
5. Legal Aid
6. AI Legal Assistant
7. Knowledge Hub
8. Smart Search
9. Contact and Feedback
10. DSA Lab (additional technical demonstration area)

The DSA Lab is a technical learning area and does not replace the nine public-facing service/learning modules.

## 7. User types

### Visitor
- Can browse all public content.
- Can change language.
- Can search, take quizzes and use the DSA Lab.
- Can submit feedback without creating an account.
- May use the AI Assistant in demo mode or connected mode, subject to clear notices.

### Content maintainer (development/admin role)
- Updates curated content through project files or controlled database seed data.
- Verifies sources and review dates before publishing changes.
- This MVP does not require a public admin login or expose an admin dashboard.

## 8. Success criteria

The MVP is successful when:
- It launches locally using documented instructions.
- All main navigation items open working pages or sections.
- English/Kannada switching works consistently.
- Dictionary search and term details work.
- Fundamental Rights and Legal Awareness content show simple and detailed views.
- Legal Aid resources link to official sources.
- Quiz scoring and answer explanations work.
- Smart Search returns relevant local content.
- Feedback can be validated and stored locally.
- DSA Lab operations visibly work.
- The AI Assistant clearly identifies whether it is in demo mode or API-connected mode.
- No feature falsely claims to submit a real application, contact an authority or provide professional legal advice.
