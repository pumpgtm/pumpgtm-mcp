---
name: linkedin-email-same-list
description: "Prepare one sequence for the same audience across LinkedIn and email, with copy and timing for each step."
metadata:
  title: "Coordinate LinkedIn and email"
  category: conversations
  connection: workspace
---

# Coordinate LinkedIn and email

## Try it

Use [audience] and [offer] to draft a LinkedIn connection, a follow-up and an email. Show the sender, timing, subject and full message for each step. Leave the sequence in draft.

## Workflow

For workspace actions, [connect the PumpGTM MCP server](https://pumpgtm.com/mcp) and confirm the intended workspace with `get_workspace`. You can draft a plan from supplied material before connecting.

1. Read `get_workspace` and identify the audience, LinkedIn sender and mailbox. For a supplied list, check duplicates and which people have work emails. A missing address is a gap to report.
2. Draft one reason to get in touch. Give each channel a purpose and show the subject, full text, delay, and what happens if the person replies. Use the tool’s supported step types and routing.
3. If asked to save the draft, use `save_sequence_draft` and return its review URL and revision. Editing an existing draft requires its full step list and current revision.
4. Show the audience, copy and sender before approval. Approving the exact draft with `set_sequence_status` makes it live. Enrolling people into a live sequence schedules outreach. Run either action only within the user’s explicit instruction. Missing-email lookups can use Energy.

## Result

A reviewable sequence with channel-specific copy and a list of people missing an address.
