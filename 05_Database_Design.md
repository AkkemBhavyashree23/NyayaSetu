# 05 — Database Design

## 1. Database choice

Use SQLite for the local student-project MVP. Keep the database file under `instance/nyayasetu.db` and exclude it from version control.

Curated learning content may live in JSON files initially. SQLite is used for feedback and any structured records that need persistence. Do not duplicate the same content in multiple places without a clear reason.

## 2. Tables

### `feedback`
| Column | Type | Rules |
|---|---|---|
| id | INTEGER | Primary key, autoincrement |
| name | TEXT | Nullable, max 80 characters |
| email | TEXT | Nullable, max 120 characters |
| category | TEXT | Required, max 40 characters |
| message | TEXT | Required, max 2000 characters |
| created_at | TEXT | Required, ISO timestamp |

Do not store confidential legal case details. The form must warn visitors not to include them.

### `quiz_attempts` (optional for MVP)
| Column | Type | Rules |
|---|---|---|
| id | INTEGER | Primary key |
| quiz_id | TEXT | Required |
| score | INTEGER | Required, non-negative |
| total_questions | INTEGER | Required, positive |
| language | TEXT | `en` or `kn` |
| completed_at | TEXT | ISO timestamp |

No user identity is required. If this table is implemented, store anonymous attempts only and explain the purpose.

### `content_metadata` (optional)
| Column | Type | Rules |
|---|---|---|
| id | INTEGER | Primary key |
| content_type | TEXT | Required |
| slug | TEXT | Required |
| source_url | TEXT | Required where applicable |
| reviewed_on | TEXT | Required |
| review_status | TEXT | Draft / reviewed |
| UNIQUE(content_type, slug) | | Unique pair |

This table is optional if equivalent metadata is kept in JSON. Choose one source of truth.

## 3. Relationships

The MVP can use a small relational database without complex foreign-key relationships. If quiz attempts are linked to quiz definitions, use `quiz_id` as a stable identifier, but do not create user accounts.

## 4. Schema guidance

- Enable foreign keys if relationships are introduced.
- Use parameterized queries.
- Use UTC ISO timestamps for stored records.
- Validate all input before insertion.
- Add indexes only when they improve a real query.
- Use transactions for writes.
- Handle database errors without showing raw SQL or stack traces to visitors.

## 5. Seed content

Keep learning content in:
- `data/rights.json`
- `data/dictionary.json`
- `data/awareness_topics.json`
- `data/quizzes.json`
- `data/translations.json`

Each legal-content record should have:
- Stable slug or ID.
- English title and body.
- Kannada title and body where reviewed.
- Keywords.
- Simple explanation.
- Detailed explanation.
- Source title.
- Official source URL.
- Jurisdiction.
- Last reviewed date.
- Review status.

Do not mark a translation or legal explanation as reviewed unless it has actually been checked.

## 6. Demo database

Provide a command or script to initialize the database, for example:
`python -m database.db`

Also document how to reset the local demo database. Never delete a user's existing database automatically without warning.
