---
title: Endorsement by Request from a Repository
description: |
  This is a workflow where the author of a preprint stored in a repository can request an endorsement from a service.
left_node: "Repository"
right_node: "Endorsement Service"
date: 2021-03-08
type: workflows
use-cases: [peer-review,endorsement]
status: published
version: 1.0.1
implementations:
  - pci
  - hal
  - digital-csic
  - dspace
  - eprints
  - apollo
  - hyrax
  - inveniordm
aliases:
  - /catalogue/workflows/repository-pci/
---

This workflow was originally developed with [Peer Community In (PCI)](https://peercommunityin.org), and so uses PCI as the example of an endorsement service in the example JSON payloads. PCI has one of the most developed endorsement services, and so it is a good example to use. PCI also has one particular requirement - that the `actor` in the request be identified with an email. COAR Notify requires that the `actor` be identified with a URI, so in this example the URI is a `mailto` URI.

However, the workflow itself is generic (not specific to PCI), and it can be used by repositories wishing to interoperate with other endorsement services.