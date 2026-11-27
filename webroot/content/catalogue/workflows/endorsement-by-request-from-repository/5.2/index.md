---
title: The endorsement service proceeds with reviewing the preprint
description: |
  The endorsement service proceeds with evaluation of the preprint until an editorial decision is reached. There are three possible outcomes.
  
  - If the editorial decision is to endorse the preprint, then the outcome is published by the endorsement service and *AnnounceReview* and *AnnounceEndorsement* notifications are sent.
  - If the editorial decision is that a revision is required, then the author is contacted to explain that resubmission will have to be made through the repository (as before). A *TentativeReject* notification is sent.
  - If the editorial decision is not to endorse the preprint, then a *Reject* notification is sent.
date: 2021-03-08
type: workflows
scope: right_node
flowchart:
  label: |
    Conduct
    Review
  flows_to: ["9a","9b","9c"]
  decision: true
---


