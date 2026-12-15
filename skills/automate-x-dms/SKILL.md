---
name: automate-x-dms
description: "Collect new followers or people who engage with future posts, then choose who enters your DM sequence."
metadata:
  title: "Review new X followers and post engagers"
  category: x
  connection: workspace
---

# Review new X followers and post engagers

## Try it

Prepare a recurring Play for [X handle] covering [new followers or future post engagers]. Use [fit criteria] and show me who would enter the DM sequence.

## Workflow

For workspace actions, [connect the PumpGTM MCP server](https://pumpgtm.com/mcp) and confirm the intended workspace with `get_workspace`. You can draft a plan from supplied material before connecting.

1. Read `get_workspace` with `view=x_posts`. Identify the intended X account, the existing new-follower and every-new-post sources, sequence status and collection blockers. For engagement on a specific post, use the single-post skill instead.
2. Draft a message for the requested source and explain the proposed audience and review mode. Show the exact copy before creating an active sequence. Reuse an appropriate existing sequence only after checking its status.
3. For an authorized new-follower Play call `reach_post_engagers` with `followers=true`, the selected account and sequence ID or approved message. Inspect the resulting Play with `list_x_plays`. Report any paused sender or collection issue as returned.
4. For future post engagement, inspect the existing every-new-post source first. To create it in the app, open [X engagers](https://app.pumpgtm.com/plays/new?kind=x) in the intended workspace and choose **Every post from now on**. Review the engagement types, fit criteria, sender, sequence and enrollment mode with the user. After setup, verify the saved source and its sequence with `get_workspace` and `list_x_plays`.
5. Keep enrollment in review mode unless the user explicitly asks to enroll future matches automatically. Show the scope, sequence and revision before changing enrollment with `set_x_play_status`. Read the saved state back and link to the Play.

## Result

A recurring Play with its source, sender, review link and a verified enrollment mode.
