# PumpGTM skills

Pick the decision or task in front of you. Each folder has a `SKILL.md` with an example request. The four planning skills include workbooks with templates and worked examples. You can use those four and `humanize-message` with your own material. The other skills use the [PumpGTM MCP server](../README.md#connect).

[Install and verify your skills](../README.md#install-the-skills) · [Browse the web catalog](https://pumpgtm.com/skills)

## Plan a campaign

| Skill | What you get |
| --- | --- |
| [pumpgtm-market-intelligence](pumpgtm-market-intelligence/SKILL.md) | Compare alternatives and build a sourced research brief. |
| [pumpgtm-buyer-signals](pumpgtm-buyer-signals/SKILL.md) | Turn customer notes into fit rules and exclusions. |
| [pumpgtm-brand-context](pumpgtm-brand-context/SKILL.md) | Draft copy in the sender’s voice and check its claims. |
| [pumpgtm-test-designer](pumpgtm-test-designer/SKILL.md) | Set an experiment’s outcome, time window and decision rule. |

## Find buyers

| Skill | What you get |
| --- | --- |
| [find-buyers](find-buyers/SKILL.md) | Find a small batch of people matching an audience. |
| [find-icp-on-linkedin](find-icp-on-linkedin/SKILL.md) | Translate good customer examples into LinkedIn targeting. |
| [reach-companies-hiring](reach-companies-hiring/SKILL.md) | Find the buyer at companies hiring for a relevant role. |
| [enrich-person](enrich-person/SKILL.md) | Look up a person and verify their current work profile. |

## Start conversations

| Skill | What you get |
| --- | --- |
| [write-cold-message](write-cold-message/SKILL.md) | Draft a first email or DM with a relevant ask. |
| [humanize-message](humanize-message/SKILL.md) | Edit a draft against a sample of your own writing. |
| [message-linkedin-post-engagers](message-linkedin-post-engagers/SKILL.md) | Follow up with the audience of one LinkedIn post. |
| [linkedin-email-same-list](linkedin-email-same-list/SKILL.md) | Coordinate LinkedIn and email steps for one list. |
| [handle-replies](handle-replies/SKILL.md) | Review pending replies and decide how to answer. |

## Work with X audiences

| Skill | What you get |
| --- | --- |
| [dm-x-post-likers](dm-x-post-likers/SKILL.md) | Review people who liked or replied to one X post. |
| [automate-x-dms](automate-x-dms/SKILL.md) | Review new followers or engagement on future X posts. |

## Contribute a change

Edit the relevant skill folder and keep workbook links relative so they survive installation. Include a first request, its expected result and any workspace action the reader must authorize. For changes to a workspace skill, check tool names and side effects against [tools.json](../tools.json).

From the repository root, run `npx skills add . --list` to check discovery. In a separate empty project, run `npx skills add /path/to/your/checkout --skill <skill-name>`, choose your agent and project scope, then try the example with sample data. Open a pull request describing the input you tested and what the agent returned.
