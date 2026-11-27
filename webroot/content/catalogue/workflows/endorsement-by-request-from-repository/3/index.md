---
title: The endorsement service processes the offer
description: |
  The endorsement service processes the offer. This offer is either an initial submission or a resubmission. This is indicated by the presence or absence of a `inReplyTo` property.
    1. The endorsement service considers the request. If the service decides not to consider the repository's resource then the process stops. The endorsement service sends a *Reject* notification.
    2. If the service decides to consider the request, the review process begins. The endorsement service sends a *TentativeAccept* notification.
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


