---
name: find-icp-on-linkedin
description: "Turn examples of good customers into LinkedIn search criteria and review the people those criteria find."
metadata:
  title: "Find people who match your best customers"
  category: find-buyers
  connection: workspace
---

# Find people who match your best customers

## Try it

We sell [product]. Our best customers are [examples], and [exclusion] rarely benefits. Propose targeting for a LinkedIn search. Stop after the targeting brief.

## Workflow

For workspace actions, [connect the PumpGTM MCP server](https://pumpgtm.com/mcp) and confirm the intended workspace with `get_workspace`. You can draft a plan from supplied material before connecting.

1. Read the examples for the buyer’s role, company size, sector and the work that makes the product useful. Mark any inferred criteria and include known exclusions.
2. Use `get_workspace` with `view=search_methods` to choose supported filters. For a size estimate use `check_campaign`. For a saved Play use `find_people` in preparation mode. Keep an estimate, a saved Play and a completed search distinct.
3. For an explicit discovery request, check workspace Energy and search within the agreed scope. Use the requested candidate count, or five for a new search with no count. Submit `find_people` with confirmed targeting and a fresh request ID. Poll the returned operation with `get_people_search`.
4. Return every candidate in retrieval order with their name, role, employer, LinkedIn URL and evidence of fit. Leave enrollment for the user’s selection and a reviewed sequence.

## Result

A targeting brief for a planning request, or a reviewable list with profile evidence for a completed search.
