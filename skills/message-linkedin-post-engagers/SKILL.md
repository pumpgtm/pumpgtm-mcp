---
name: message-linkedin-post-engagers
description: "Draft a follow-up for the people who reacted or commented on one LinkedIn post, then review the audience before enrollment."
metadata:
  title: "Follow up on a LinkedIn post"
  category: conversations
  connection: workspace
---

# Follow up on a LinkedIn post

## Try it

Use this LinkedIn post [URL] and the resource I offered [link] to draft a connection follow-up. Show me what would happen before starting the Play.

## Workflow

For workspace actions, [connect the PumpGTM MCP server](https://pumpgtm.com/mcp) and confirm the intended workspace with `get_workspace`. You can draft a plan from supplied material before connecting.

1. Ask for the post URL, promised resource and sender. Read `get_workspace` to confirm the intended workspace and LinkedIn account. A single-post request covers that post only.
2. Draft the exact message someone would receive after accepting the connection, including the supplied resource link. Show any follow-ups, sender and audience. Make clear that the direct post action enrolls the post’s reactors and commenters, up to the collection limit.
3. If the user needs to qualify people individually, stop at this draft or use a supported discovery method from `get_workspace` with `view=search_methods` for a separate review batch. Keep the direct enrollment action out of that path.
4. Only after the user authorizes the displayed copy and full audience, call `reach_post_engagers` with the post URL and approved message. Check progress with the returned Play ID. Report found, enrolled and sent separately.

## Result

A ready-to-review message and a precise audience. After an authorized run, return the Play link and the counts reported by PumpGTM.
