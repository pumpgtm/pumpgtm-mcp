---
name: reach-companies-hiring
description: "Use a recent job opening as a timing signal and find the person who owns the work at that company."
metadata:
  title: "Find buyers at companies that are hiring"
  category: find-buyers
  connection: workspace
---

# Find buyers at companies that are hiring

## Try it

We sell [product] to [buyer]. Look for companies hiring [role] in the last [number] days. Show the targeting first and explain how the hire relates to our offer.

## Workflow

For workspace actions, [connect the PumpGTM MCP server](https://pumpgtm.com/mcp) and confirm the intended workspace with `get_workspace`. You can draft a plan from supplied material before connecting.

1. Identify two roles separately: the open role that signals a change and the buyer who owns the problem. Ask what to exclude and how recent a posting should be.
2. Read `get_workspace` with `view=search_methods` and map the signal to `currentCompanyHiringRolesAny` and `currentCompanyHiringPostedWithinDays`. Apply the buyer’s titles separately. For planning, return the filters and one question that would confirm the need.
3. For requested discovery verify Energy coverage, then use `find_people` within the agreed audience and count. Use five for a new search with no count. Poll the operation ID with `get_people_search` until it reaches a terminal state.
4. Show every candidate in returned order with the buyer’s role, company, LinkedIn URL and available hiring evidence. Label gaps. A job posting supports a timing hypothesis. Ask which people the user wants to enroll before changing any sequence.

## Result

A buyer list that distinguishes the open job from the decision-maker and shows the available evidence for each match.
