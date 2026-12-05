# M1 --- Research and Design Sign-off

**Date:** 5 December 2026\
**Status:** COMPLETE\
**Verification:** Claude --- READY FOR M1 SIGN-OFF

## 1. Milestone outcome

M1 completes the research review, synthesis and V1 design refinement for
Nova's core research focus:

**Contextual Continuity & Conversational State Awareness.**

The literature review, comparative synthesis, research gap and working
research question have been reviewed and verified.

## 2. Research outcome

Working research question:

> How can an AI companion recognise, represent and update a user's
> evolving stance towards ideas, intentions and decisions across
> extended interactions?

The research gap remains focused on maintaining a persistent, revisable
record of the user's stance towards individual ideas, intentions and
decisions across sessions, including evidence behind meaningful changes
and whether an idea originated with the user or the AI.

This is framed as an engineering-and-evaluation investigation, not a
claim of proven novelty.

## 3. Approved V1 architecture

The existing five-table SQLite architecture is retained:

-   `conversations`
-   `messages`
-   `discussions`
-   `memory_items`
-   `memory_history`

The four classification dimensions remain:

-   `type`
-   `state`
-   `origin`
-   `response`

No additional table, classification dimension or state is introduced.

Commitment × resolved remains prohibited.

Adoption is derived, not stored. Nova-originated items begin unresolved;
user adoption or confirmation is recorded through a separate,
evidence-backed state change.

## 4. Approved behavioural principles

-   Every state transition requires supporting user evidence.
-   Only the user's own present position justifies a transition.
-   High interpretation confidence cannot independently authorise a
    transition.
-   Low interpretation confidence may block a transition; Nova should
    apply the smallest change supported by the evidence.
-   Response values are `none`, `acknowledged` and `deferred`, subject
    to the approved baseline compatibility rule.
-   `last_verified` follows the event-specific rules in the
    implementation baseline.
-   Historical evidence and meaningful transitions are preserved.

## 5. V1.1 boundary

D-019, `nova_recommendation_requested`, is documented as an accepted
minimal V1.1 addition. It remains distinct from the V1 core
implementation scope.

## 6. Evaluation direction

The evaluation plan uses multi-session scenarios, evidence-flip
comparisons, held-out evaluation cases, structured outputs and explicit
failure categories.

Gold labels must be fixed before Nova is run on each scenario. The
full-context baseline must produce comparable structured state outputs.

## 7. Implementation note

When a Nova-originated item is created and the user responds in the same
interaction, the user's response must be recorded as a separate
`response_change` event citing the user's message. This follows the
existing provenance requirement and does not require an architecture
change.

## 8. Verification and sign-off

The corrected research workbook was independently reviewed by Claude.

All eight final verification checks passed. No remaining substantive
contradictions with the 4 December implementation baseline were
identified.

**M1 is complete.**

The next phase is M0 and preparation of the Nova walking skeleton,
following the approved implementation boundary.
