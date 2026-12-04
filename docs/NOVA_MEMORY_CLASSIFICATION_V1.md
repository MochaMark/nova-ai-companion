# NOVA --- MEMORY CLASSIFICATION V1

**Date:** 18 November 2026\
**Version:** 1.0\
**Status:** Frozen for initial prototype implementation\
**Focus:** Contextual Continuity & Conversational State Awareness

## 1. Purpose

This specification defines how Nova identifies, classifies and tracks
meaningful information extracted from conversations. The objective is to
preserve not only what was said, but how information was introduced, how
the user's position develops, what remains unresolved, and where a
conversation should continue.

## 2. Classification dimensions

  Dimension   Purpose
  ----------- --------------------------------------------
  Type        What kind of information is this?
  State       What is its current conversational status?
  Origin      Who introduced the information?
  Response    How has the user responded to it?

These dimensions are independent. Type describes content, state
describes status, origin describes provenance, and response describes
the user's reaction.

## 3. Memory types

  -----------------------------------------------------------------------
  Type                    Definition              Example
  ----------------------- ----------------------- -----------------------
  `idea`                  A concept, possibility, "We could introduce
                          suggestion or proposed  voice interaction."
                          approach.               

  `decision`              A choice or position    "We're going with
                          reached between         SQLite."
                          alternatives.           

  `question`              An inquiry or matter    "Should we use
                          requiring an answer.    embeddings?"

  `preference`            A preference explicitly "I prefer working in
                          expressed by the user.  the evenings."

  `observation`           A relevant fact or      "My laptop runs
                          observation.            Windows."

  `commitment`            An intended action,     "I'll finish the
                          promise or undertaking. prototype by January."
  -----------------------------------------------------------------------

**Rules:** Type describes content, not firmness. "Maybe" and
"definitely" affect state, not type. A choice between alternatives is a
decision; an undertaking to perform an action is a commitment. If both
are expressed, the extractor determines whether one or two items are
appropriate.

## 4. Conversational states

  -----------------------------------------------------------------------
  State                               Definition
  ----------------------------------- -----------------------------------
  `established`                       An understanding, position,
                                      preference or decision currently
                                      accepted or agreed upon.

  `tentative`                         A specific candidate position
                                      exists, but remains provisional.

  `unresolved`                        A question or matter remains open
                                      without a settled answer or
                                      preferred position.

  `resolved`                          A previously open question has
                                      received an established answer or
                                      reached a resolution.

  `rejected`                          An idea, proposal or position has
                                      been explicitly declined or
                                      abandoned.
  -----------------------------------------------------------------------

`changed` is an event, not a current state. `unknown` is not stored;
uncertainty is handled through confidence, retrieval and clarification.
Rejection requires explicit user evidence. Silence is never rejection.
Deferred questions remain unresolved.

### 4.1 Resolved questions and answer items

A question is `resolved` when at least one linked answer item is
`established`. The answer is stored as a separate memory item,
classified according to its content. Tentative answers do not resolve
the question.

`memory_items.answers_item_id` is a nullable self-referencing foreign
key on an answer item, pointing to the question it answers. Multiple
answers may point to one question.

-   An answer that replaces an established answer revises the existing
    answer item.
-   An answer that adds to an existing answer creates a separate item.
-   If replacement versus addition is unclear, lower confidence and ask
    rather than silently choosing.
-   If all established answers are rejected, the question reopens to
    `unresolved`.
-   Update the answer and question consistently in the same transaction.
-   The relationship is machine-readable through `answers_item_id`;
    history `reason` can provide additional explanation.

## 5. Origin

  -----------------------------------------------------------------------
  Origin                              Meaning
  ----------------------------------- -----------------------------------
  `user_stated`                       Explicitly introduced by the user.

  `nova_proposed`                     Originally introduced by Nova.

  `nova_inferred`                     Inferred by Nova from
                                      conversational or other evidence.
  -----------------------------------------------------------------------

Origin is assigned at creation and remains attached to the original item
even if the user later adopts it. Nova must not attribute its
suggestions to the user.

An unconfirmed `nova_inferred` item starts as `unresolved`. User
confirmation moves it to `established`, or to `tentative` if the user's
confirmation itself is hedged. Its origin remains `nova_inferred`.
If message evidence exists, cite the most representative supporting user
message and describe the broader pattern in `reason`. If the inference
relies on non-message evidence (such as session metadata),
`source_message_id` may be null and the evidence must be described in
`reason`.

Nova messages may be used as context, but never as evidence of the
user's position, acceptance, rejection or change.

## 6. Response

  -----------------------------------------------------------------------
  Response                            Meaning
  ----------------------------------- -----------------------------------
  `none`                              No identifiable response has been
                                      recorded, or no response value
                                      currently applies.

  `acknowledged`                      The user acknowledged the
                                      information without clearly
                                      adopting or rejecting it.

  `deferred`                          The user explicitly postponed
                                      consideration or action.
  -----------------------------------------------------------------------

Response is separate from origin and state, and is meaningful while an
item is `unresolved`. Acknowledgement is not acceptance; deferral is not
rejection. Explicit exploration can move an item to `tentative`;
acceptance to `established`; rejection to `rejected`.

`response` must be `none` whenever state is not `unresolved`. When an
item leaves `unresolved`, reset current response to `none`, retaining
prior values in history. Silence or a subject change does not create a
response change.

Examples: - Nova proposes; user says "Interesting": `unresolved`,
`nova_proposed`, `acknowledged`. - Nova proposes; user says "Maybe
later": `unresolved`, `nova_proposed`, `deferred`. - Nova proposes; user
says "Let's explore it": `tentative`, `nova_proposed`, `none`.

## 7. State transitions and evidence

### 7.1 User evidence

Only user messages can establish a change in the user's position. The
extraction model may propose a transition, but it must be supported by
an appropriate user message.

A short reply such as "Sure" may require the preceding Nova message as
context. The Nova message is context, not cited evidence; the user's
reply is the evidence.

### 7.2 Historical preservation

Existing memory must not be silently overwritten. Previous information
is preserved in `memory_history`.

### 7.3 Replacement versus rejection

When a user clearly replaces an existing position, record a content
revision and preserve the previous value. Example: "We'll visit Tokyo"
followed by "Actually, let's visit Osaka instead." If an idea is
explicitly abandoned without replacement, use `rejected`.

### 7.4 Deferral

A postponed question remains `unresolved`, with response `deferred`. V1
does not support deferral as a separate response value for an item
already `tentative`; this is a known limitation.

### 7.5 Uncertainty

When uncertain, the extractor should favour the less committed
interpretation and lower confidence. Nova should request clarification
when uncertainty materially affects retrieval or responses.

### 7.6 Update-aware extraction

The extraction step receives existing memory items from the relevant
discussion and decides whether to create, update, resolve/reopen a
question, add an answer, or request clarification. It must not blindly
create a new item for every statement. Duplicate or conflicting records
are flagged for review rather than automatically repaired in V1.

## 8. Confidence and verification

Confidence is Nova's estimate that its interpretation accurately
reflects the information and the user's current position. It is not a
measure of how strongly the user feels.

-   Numeric value between 0 and 1; heuristic, not calibrated
    probability.
-   Low confidence can trigger clarification.
-   Staleness is assessed during retrieval; routine staleness decay is
    not logged as an event.
-   Confidence alone must never move an item to a more committed state.

A `verified` event records explicit, unhedged user reconfirmation when
no other item property changes. "I think so" is not sufficient.
`last_verified` is updated to the latest user message supporting the
item's current status, whether it is a pure reconfirmation or a change.
If a message both reconfirms and changes an item, use the
higher-precedence event label while still updating `last_verified`.

A user confirmation of a `nova_inferred` item may move it from
`unresolved` to `established`, or to `tentative` if the confirmation is
itself hedged; origin remains `nova_inferred`. A fixed confidence value
after verification is deferred.

## 9. Historical tracking

  -----------------------------------------------------------------------
  Event                               Meaning
  ----------------------------------- -----------------------------------
  `created`                           A new memory item was created.

  `state_change`                      Conversational state changed.

  `response_change`                   User response changed.

  `content_revision`                  Stored content was revised.

  `verified`                          Explicit, unhedged user
                                      reconfirmation with no other
                                      change.

  `confidence_change`                 Confidence changed without state,
                                      response, content or verification
                                      change.
  -----------------------------------------------------------------------

Event-label precedence when multiple properties change:

1.  `state_change`
2.  `response_change`
3.  `content_revision`
4.  `verified`
5.  `confidence_change`

A history row preserves every changed field regardless of its event
label. Validation checks actual previous/new values, not just the label.
A `confidence_change` event cannot change state and does not require a
user source message.

History records preserve the memory item, event type, previous/new
values where applicable, supporting source message where applicable,
reason and timestamp. The original source message remains unchanged.

## 10. Database architecture and implementation requirements

V1 uses five SQLite tables:

  Table              Responsibility
  ------------------ ----------------------------------------------------
  `conversations`    Conversation sessions.
  `messages`         Messages, roles, content, ordering and timestamps.
  `discussions`      Broader topics across conversations.
  `memory_items`     Extracted information and current classifications.
  `memory_history`   Changes to memory items over time.

`memory_items` includes nullable `answers_item_id`, a self-reference to
the question answered.

### Source-message validation

-   `state_change` and `response_change` require a supporting user
    message.
-   `content_revision` and `verified` require the user message
    supporting the revision or verification.
-   A `created` event for `nova_proposed` may reference the original
    Nova message.
-   A `created` event for `user_stated` must reference the supporting
    user message.
-   A `created` event for `nova_inferred` uses representative user
    evidence where available; non-message evidence may have a null
    source and must be described in `reason`.
-   Nova messages may be extraction context but never evidence of the
    user's position.
-   `confidence_change` may have a null source message.

### Other implementation requirements

-   Messages record speaker role.
-   Enable SQLite foreign keys on every connection.
-   Validate type, state, origin, response and event values.
-   Constrain confidence to 0--1.
-   Store timestamps as UTC ISO 8601.
-   Initial memory creation produces a history record.
-   Preserve the original source message.
-   `response` must be `none` whenever state is not `unresolved`.
-   A `resolved` question must have at least one linked established
    answer.
-   Consistency checks flag resolved questions without established
    answers and non-unresolved items whose response is not `none`.
-   Update answer and question state in the same transaction.
-   All memory changes pass through one controlled update function
    inside a database transaction. If validation or history insertion
    fails, roll back.

## 11. Known V1 limitations

  -----------------------------------------------------------------------
  Limitation              V1 approach             Future consideration
  ----------------------- ----------------------- -----------------------
  Multiple supporting     One representative user `memory_sources` table
  messages for inferred   source where available; 
  memories                broader pattern in      
                          `reason`                

  Non-message evidence    Null source and         Structured evidence
                          evidence in `reason`    sources

  Multiple people         Single-user model       Relationship-based
  responding                                      response tracking

  Commitment completion   Not independently       Completion lifecycle
                          tracked                 

  Deferring an already    Not supported           Expanded response
  tentative item                                  handling

  Automatic duplicate     Flag for review         Safe reconciliation
  repair                                          

  Strict validation that  Deferred                Application validation
  answer links point to                           
  questions in the same                           
  discussion                                      

  Confidence threshold    Not defined             Evaluation-based
  for logging                                     threshold

  Fixed confidence after  Deferred                Calibration and testing
  verification                                    

  Cross-discussion        Basic discussion        Advanced relationship
  connections             association             model

  Proactive               Limited initial         Continuity Manager
  reintroduction          functionality           

  Separate memory         Deferred unless         Future schema revision
  source/relationship     evaluation requires     
  tables                  them                    
  -----------------------------------------------------------------------

## 12. Evaluation requirements

Prepare approximately 20--25 manually labelled examples before model
evaluation. Cover all types, states, origins, responses, ambiguity,
partial answers, Nova proposals, short context-dependent replies,
deference, acceptance with modification, subject changes, inferred
memories, question reopening, and update-versus-create decisions.

Evaluate: 1. Type accuracy. 2. State accuracy. 3. Origin accuracy. 4.
Response accuracy. 5. Historical transition accuracy. 6. Source/evidence
validity. 7. Update-versus-create accuracy. 8. Consistency across
similar examples.

Manual expected labels must be approved before model outputs are
examined. Disagreements are evaluation evidence, not automatically model
failures.

## 13. Architectural principles

1.  Memory preserves context, not just isolated statements.
2.  Type and state remain separate.
3.  Origin remains distinct from user response.
4.  Acknowledgement is not agreement.
5.  Silence is not acceptance or rejection.
6.  Nova must not invent user positions.
7.  Changes preserve history.
8.  Uncertainty is acknowledged, not concealed.
9.  Architecture remains modular and extensible.
10. Complexity remains proportionate to the research prototype.

## 14. V1 scope and implementation sequence

The conceptual model is frozen for the initial prototype. Further
changes should be driven by evaluation.

1.  Complete manually labelled evaluation dataset.
2.  Configure model API and run a test.
3.  Implement SQLite schema and initialisation script.
4.  Build basic conversation loop.
5.  Implement memory extraction and update-aware extraction.
6.  Evaluate classification and update consistency.
7.  Implement contextual retrieval and conversation resumption.

Cross-conversation reasoning and proactive reintroduction remain future
priorities.

**Core objective:** Nova should remember not only what was discussed,
but how information was introduced, how the user's position developed,
what remains unresolved, and where the conversation should continue.

**Status:** V1 frozen for initial implementation.
