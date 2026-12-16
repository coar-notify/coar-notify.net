---
title: The review service processes the offer
description: |
  The review service processes the offer.
    1. The review service considers the request. If the service decides not to consider the repository's resource then the process stops. The review service sends a *Reject* notification.
    2. If the service decides to consider the request, the review process begins. The review service sends a *TentativeAccept* notification.
date: 2021-03-08
type: workflows
scope: right_node
flowchart:
  label: |
    Process
    Request
  flows_to: ["4a","4b"]
  decision: true
---


