---
name: dm-x-post-likers
description: "Collect likes or replies from one X post and review which people belong in a DM sequence."
metadata:
  title: "Review people who liked an X post"
  category: x
  connection: workspace
---

# Review people who liked an X post

## Try it

For this X post [URL], prepare a Play for likes only. Use [audience rule] and show me the DM before creating a sequence.

## Workflow

For workspace actions, [connect the PumpGTM MCP server](https://pumpgtm.com/mcp) and confirm the intended workspace with `get_workspace`. You can draft a plan from supplied material before connecting.

1. Read `get_workspace` with `view=x_posts`. Confirm the X handle and post URL, then choose likes, replies or both from the request.
2. Show the DM, audience rule and intended sequence. An existing sequence keeps its status. Supplying a new message to `reach_post_engagers` creates an approved active sequence, so get approval for that copy first.
3. For an authorized collection use the X post URL, engagement choice and selected sequence ID or approved message. The new X Play normally collects for review. Read back the returned Play, its enrollment mode and any polling blocker.
4. Show the review link and candidate evidence. Enroll only selected people into the named sequence when instructed. Report the actual counts for collection, enrollment and sends.

## Result

The X Play link and its review queue, with the status of the sequence that would send the DM.
