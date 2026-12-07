---
title: Check dependencies and record an outcome
description: Assess approval or rejection impact, handle picklist aggregates and stale review data, and record a justified status change.
---

A review outcome can affect referenced or dependent content, not only the proposal shown
at the top of the page. Choose the intended outcome to see which other resources it would affect.

## Check impact and record the decision

1. Open the submitted review item.
2. Start the approval or rejection action.
3. Inspect approval or rejection dependencies and any aggregate members.
4. For **Approve**, review the Pending review items this proposal relies on. Approval
   also approves those items. For **Reject**, review the Pending review items that rely
   on this proposal. Rejection also rejects those items.
5. Confirm the impact and enter your comment. Rejection requires a reason. The
   approval comment is optional in the form. Follow the working group's requirements
   for recording its decision.
6. Record the outcome and verify the resulting statuses.

If the proposal changes before you confirm, the decision is refused. The form clears
the confirmation and requests the current dependencies. Review the list again before
confirming, even if the intended outcome is the same.

## Picklist aggregate behavior

Review the picklist parent and all values together. The values are not separately
submitted decisions. If an aggregate member changes, reload the complete aggregate before
deciding.

## Replacement and deprecation

When a proposal declares `Replaces`, assess both the proposed resource and the effect on
the referenced version. The old identifier remains resolvable for traceability but can be
marked Deprecated. Confirm that the relationship is exact before approval.

These consistency checks prevent a valid decision from being applied to a different
item set than the one assessed. They do not replace domain judgement or the applicable
governance process. Return to [Review a submission](reviewer-workflow.md) for the full
Reviewer journey.
