# NOVA — Reconciliation and Implementation Baseline
**Date:** 4 December 2026  
**Status:** Approved baseline for the V1 walking-skeleton implementation  
**Scope:** Records the decisions approved before M0. It consolidates the current implementation boundary; it does not introduce a new architecture.

---

## 1. V1 purpose

Nova's prototype focus is **Contextual Continuity & Conversational State Awareness**: maintaining a persistent, revisable record of a user's stance towards individual ideas, intentions, questions and decisions across sessions, while preserving origin and supporting evidence.

The V1 architecture remains exactly five SQLite tables:

1. `conversations`
2. `messages`
3. `discussions`
4. `memory_items`
5. `memory_history`

No additional tables, temporal graph, relationship subsystem, or new classification dimension are introduced.

## 2. Approved database conventions

- SQLite foreign-key enforcement is enabled on every connection.
- Foreign keys use the same prefixed name as the primary key they reference.
- Primary keys are `conversation_id`, `message_id`, `discussion_id`, `item_id`, and `history_id`.
- Timestamps are stored as UTC ISO 8601 text.
- Insert functions accept an explicit timestamp for synthetic evaluation scenarios. During scenario processing, “now” for all writes (memory items, history events, and cached timestamps) is the `created_at` of the message being processed. Real current UTC time is used only in live use. Conversation and message insert functions use an explicitly supplied scenario timestamp, falling back to current UTC time only when none is supplied.
- No cascading deletes. Use restrictive/default foreign-key behaviour to protect cited evidence.
- One fresh database file is used per evaluation scenario run. There is no scenario or user column.
- Evaluation data is synthetic only, as defined in D-020.

## 3. Approved table specifications

These are the approved column-level requirements. Implementation details must preserve them.

### 3.1 `conversations`

| Column | Definition |
|---|---|
| `conversation_id` | INTEGER PRIMARY KEY |
| `created_at` | TEXT NOT NULL, UTC ISO 8601 |

A conversation represents one individual session. The transcript itself is stored as individual rows in `messages`.

### 3.2 `messages`

| Column | Definition |
|---|---|
| `message_id` | INTEGER PRIMARY KEY |
| `conversation_id` | INTEGER NOT NULL, FK → `conversations.conversation_id` |
| `role` | TEXT NOT NULL, CHECK: `user` or `nova` |
| `content` | TEXT NOT NULL |
| `sequence_number` | INTEGER NOT NULL, CHECK >= 1 |
| `created_at` | TEXT NOT NULL, UTC ISO 8601 |

Additional constraints and behaviour:

- `UNIQUE (conversation_id, sequence_number)`.
- Sequence numbering starts at 1 within each conversation.
- No `discussion_id` column on messages.
- The database stores Nova's role as `nova`; API request construction translates it to the provider's `assistant` role.
- The system prompt is not part of the transcript.
- Record model name and prompt version in an external evaluation run log, not in these tables.

### 3.3 `discussions`

| Column | Definition |
|---|---|
| `discussion_id` | INTEGER PRIMARY KEY |
| `title` | TEXT NOT NULL |
| `created_at` | TEXT NOT NULL, UTC ISO 8601 |

A discussion represents a continuing topic that can span multiple conversation sessions.

Relationship design:

- Each `memory_items` row belongs to one discussion through its required `discussion_id`.
- Messages are not individually assigned to discussions.
- A discussion's evidence messages are reached through the source messages of its memory items and history events.
- When surrounding context is needed, retrieve neighbouring messages using their conversation and sequence number.

**Discussion matching happens before item matching.** The extraction process first identifies an existing discussion or proposes a new discussion title. It then determines whether each candidate is a new memory item or an update to an existing item. If time is constrained, use one discussion per evaluation scenario and omit the discussion-matching step for that run.

### 3.4 `memory_items`

| Column | Definition |
|---|---|
| `item_id` | INTEGER PRIMARY KEY |
| `discussion_id` | INTEGER NOT NULL, FK → `discussions.discussion_id` |
| `source_message_id` | INTEGER NOT NULL, FK → `messages.message_id` |
| `content` | TEXT NOT NULL |
| `type` | TEXT NOT NULL; CHECK in `idea`, `decision`, `question`, `preference`, `commitment`, `observation` |
| `state` | TEXT NOT NULL; CHECK in `established`, `tentative`, `unresolved`, `resolved`, `rejected` |
| `origin` | TEXT NOT NULL; CHECK in `user_stated`, `nova_proposed`, `nova_inferred` |
| `response` | TEXT NOT NULL DEFAULT `none`; CHECK in `none`, `acknowledged`, `deferred` |
| `confidence` | REAL NOT NULL, CHECK between 0 and 1 |
| `nova_recommendation_requested` | INTEGER NOT NULL DEFAULT 0, CHECK in 0 and 1 |
| `answers_item_id` | INTEGER NULL, self-FK → `memory_items.item_id`; CHECK not equal to `item_id` |
| `created_at` | TEXT NOT NULL, UTC ISO 8601 |
| `updated_at` | TEXT NOT NULL, UTC ISO 8601; cached value |
| `last_verified` | TEXT NULL, UTC ISO 8601; cached value |

Database checks:

```sql
CHECK (state = 'unresolved' OR response = 'none')
```

```sql
CHECK (
    (type = 'question'
        AND state IN ('unresolved', 'resolved', 'rejected'))
    OR
    (type <> 'question'
        AND state <> 'resolved')
)
```

Python validation is responsible for:

- `answers_item_id` pointing to an item whose type is `question`.
- The full question/answer consistency rules: a resolved question has at least one linked established answer; tentative answers do not resolve it; if all established answers are rejected, the question reopens.
- `origin`, `type`, `discussion_id`, and `source_message_id` are immutable after creation; `answers_item_id` is set only at creation. A misclassified item is corrected by rejecting it and creating a new item, not by editing it.
- Response/state compatibility and resetting response to `none` in the same write when an item leaves `unresolved`.
- D-019 delegation rules, including that the flag may be set on `unresolved` or `tentative` items, regardless of origin, only when the user explicitly delegates judgement.
- All source-message and evidence requirements.

Classification rules:

- The six `type` values and five `state` values above are the frozen V1 vocabulary.
- `changed` is a history event concept, not a stored state. `unknown` is not a stored state.
- `response` is independent of origin. It is meaningful while an item is `unresolved`; it must be `none` whenever the state is not `unresolved`.
- The only response values are `none`, `acknowledged`, and `deferred`. Do not use `positive`, `accepted`, or `declined`.
- Positive appraisal is not adoption. For example:
  - “Great idea, but no” → `rejected`, response `none`.
  - “I like that idea” / “That makes sense” → `unresolved`, response `acknowledged`.
  - “Let's include it” → `established`, response `none`.
  - “Not right now” → `unresolved`, response `deferred`.
- When an item leaves `unresolved`, response resets to `none`. If state and response change together, record one `state_change` history event preserving both changed fields.
- An unconfirmed `nova_inferred` item starts as `unresolved`. User confirmation moves it to `established` (or `tentative` if the user's confirmation is itself hedged); its origin does not change.
- Adoption is derived, not stored: a `nova_proposed` item is adopted when it becomes `established` with the latest `state_change` supported by a user message. No adoption column.
- `answers_item_id` is retained as a nullable self-reference on the answer item, pointing to the question it answers.
- `source_conversation_id` is not stored; derive the conversation through `source_message_id` → `messages.conversation_id`.

Type–state validity:

| Type | Established | Tentative | Unresolved | Resolved | Rejected |
|---|:---:|:---:|:---:|:---:|:---:|
| Idea | ✓ | ✓ | ✓ | — | ✓ |
| Decision | ✓ | ✓ | ✓ | — | ✓ |
| Question | — | — | ✓ | ✓ | ✓ |
| Preference | ✓ | ✓ | ✓ | — | ✓ |
| Commitment | ✓ | ✓ | ✓ | — | ✓ |
| Observation | ✓ | ✓ | ✓ | — | ✓ |

`resolved` means a question has been answered. V1 does not track commitment completion. The matrix is enforced in SQLite by the CHECK above and also validated in Python.

Cached timestamps:

- `updated_at` and `last_verified` are technically derivable from history but are retained as cached values because retrieval reads them often.
- Only the controlled write function updates them, in the same transaction as the corresponding history event.
- A test must verify that the cached values agree with the history.
- `updated_at` is set to the processing timestamp for each successful item update. `last_verified` follows the event-specific rules immediately below.
- `last_verified` is a cached timestamp taken from the cited user message's `created_at`, not from the time the code runs.
- Set or update `last_verified` on `created` only for `user_stated` items, and on `state_change`, `response_change`, `content_revision`, and `verified` events when supported by a user message.
- Do not update `last_verified` for `delegation_change` or `confidence_change`. Delegating judgement does not verify the item's current status; a confidence adjustment is Nova's interpretation, not user confirmation.
- It is not simply the most recent mention. It records the latest user evidence supporting the item's current status.
- Explicit, unhedged reconfirmation without another property change creates a `verified` event. “I think so” is not sufficient.

### 3.5 `memory_history`

| Column | Definition |
|---|---|
| `history_id` | INTEGER PRIMARY KEY |
| `item_id` | INTEGER NOT NULL, FK → `memory_items.item_id` |
| `event_type` | TEXT NOT NULL; CHECK against the seven event values below |
| `previous_values` | TEXT NULL; valid JSON when present |
| `new_values` | TEXT NULL; valid JSON when present |
| `source_message_id` | INTEGER NULL, FK → `messages.message_id` |
| `reason` | TEXT NOT NULL, non-empty after trimming |
| `created_at` | TEXT NOT NULL, UTC ISO 8601 transaction time |

Permitted event values:

- `created`
- `state_change`
- `response_change`
- `content_revision`
- `delegation_change`
- `verified`
- `confidence_change`

JSON validity checks:

```sql
CHECK (previous_values IS NULL OR json_valid(previous_values))
CHECK (new_values IS NULL OR json_valid(new_values))
CHECK (length(trim(reason)) > 0)
```

JSON shape rules:

- `created`: `previous_values` is NULL; `new_values` is the full initial snapshot.
- Update events: both values contain only fields changed by that operation, with matching keys. The only permitted update keys are `content`, `state`, `response`, `confidence`, and `nova_recommendation_requested`.
- `verified`: both values are NULL because no item property changes.
- Cached fields `updated_at` and `last_verified` are excluded from JSON snapshots.

Evidence rules:

- The `created` event's `source_message_id` always equals the item's `source_message_id`.
- For a Nova inference supported by several messages, use the latest relevant message as the source; identify additional supporting messages in `reason`.
- `state_change`, `response_change`, `content_revision`, `verified`, and `delegation_change` require a supporting user message. Python verifies that the referenced message has `role = 'user'`.
- `confidence_change` may have a NULL source message.
- `source_message_id` is nullable at the table level to permit events such as `confidence_change`; event-specific requirements are validated in Python.

Event precedence when multiple properties change in one operation:

1. `state_change`
2. `response_change`
3. `content_revision`
4. `delegation_change`
5. `verified`
6. `confidence_change`

`created` is the initial creation event, not part of update-event precedence. A history row preserves every changed field regardless of its event label. If state and response change together, one `state_change` event records both.

History rows are immutable: Python does not update or delete them. A correction is recorded as a new event. No cascading deletes are permitted.

---

## 4. Core implementation rules

- One extraction operation per incoming user message.
- The extraction operation receives the current user message, a small amount of preceding context, relevant existing items from the identified discussion, and the frozen V1 rules.
- The model proposes structured changes; Python validates them and controls all database writes. The model does not write directly to SQLite.
- Selection and classification are separate.
- Discussion matching occurs before item matching.
- The maximum of five new items per message is applied after candidate selection; Python enforces the limit in original message order. Updates are not capped. `item_limit_reached` is an extraction-output diagnostic and is also recorded in the evaluation run log; it is not a database column. It is true only when eligible candidates were omitted.
- If any output in a batch fails validation, do not partially write the batch.
- Memory item changes and their corresponding history events are written atomically in one transaction.
- Preserve original source messages and meaningful prior states.
- State transitions require evidence from the user's message, not Nova's own previous messages, model confidence, repetition alone, or recency alone.
- Confidence describes Nova's certainty in its interpretation; it does not represent the user's certainty and cannot independently change the user's state.
- An ambiguous “Let's explore it” is not automatically tentative. “Maybe we should do that” is the evaluation example for a tentative position. The ambiguous exploration case requires gold-label review.

## 5. D-019 — Delegation (accepted, minimal V1.1)

**Status:** Accepted, 4 December 2026.

- Add `nova_recommendation_requested` to `memory_items`, INTEGER 0/1, NOT NULL, default 0.
- Add `delegation_change` to `memory_history`.
- Delegation is independent of `state`, `response`, and `origin`.
- It may be set for `unresolved` or `tentative` items when the user explicitly delegates judgement.
- Delegation can apply to `user_stated`, `nova_proposed`, or `nova_inferred` items, provided the user explicitly delegates and the referent is clear.
- `delegation_change` requires a supporting user message.
- Rejecting Nova's recommendation does not automatically withdraw delegation.
- Delegation of judgement never authorises Nova to take action.
- Do not add an action-restriction subsystem, staleness thresholds, or other deferred delegation features in V1.

Evaluation cases involving delegation must use the dedicated flag and event rather than relying on phrases in `reason`. “Either's fine with me” remains a negative control unless it clearly delegates judgement. “Choose whichever hotel you think is best, but don't make the reservation” is delegation, not action authority.

## 6. D-020 — Synthetic data and repository safeguards (accepted, tightened)

**Status:** Accepted, 4 December 2026.

V1 development, testing, evaluation and demonstration use synthetic conversations only: fictional test conversations containing no real personal information about the user or other people. Rewriting real-life details as scripts does not make them synthetic.

M0 safeguards:

- API key stored in `.env`.
- `.env` and `*.db` are listed in `.gitignore`.
- No credentials, API keys or tokens in code, databases, logs or memory.
- Review ignore rules before pushing to Git.
- Use one fresh database file per evaluation scenario run.

Before storing any real conversation:

1. Review provider data handling.
2. Decide where the database file will live.
3. Define deletion.

No privacy safeguard is claimed unless implemented and tested. V1 evaluation results must not be presented as evidence of performance on real conversations. Privacy and consent mechanisms remain deferred.

## 7. Decisions and boundaries preserved

- Five-table SQLite architecture remains unchanged.
- No `unknown` stored state, adoption column, `source_conversation_id`, message-to-discussion link, `discussion_messages` table, temporal validity fields, or commitment-completion lifecycle.
- No new table for consent, relationships, provenance, or temporal graphs.
- The existing `answers_item_id` relationship remains.
- `last_verified` and `updated_at` remain as cached values, updated transactionally and checked against history.
- D-019 and D-020 are accepted; they are not open decisions.
- The full type–state matrix above is the approved V1 matrix.

## 8. M0 — repository preparation

After this baseline is saved in `docs/`:

1. Inspect the repository and current Git status.
2. Commit the existing `src/` files.
3. Add and verify `.gitignore` rules for `.env`, `*.db`, database backups and private runtime data.
4. Create `.env` for the API key; keep secrets out of source control.
5. Set up the Python virtual environment and dependencies.
6. Place the approved classification specification and this baseline in `docs/`.
7. Verify the repository contents and ignore rules before any push.

M0 is preparation only. Once complete, begin the limited walking skeleton using the approved five-table design. Do not reopen settled architecture decisions during implementation unless actual code or a reproducible test exposes a concrete inconsistency.
