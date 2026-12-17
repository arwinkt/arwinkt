![Arwind | AI automation and internal tools](./signal.png)

I got into Python while running an online store. Checking orders, tracking shipments and looking for spikes in ad costs meant opening the same tabs every morning. I started writing tools to tell me **what changed and what needed my attention**.

Today I study IT at QUT and build AI workflows and internal software. I’m interested in roles where I can work directly with the people who use what I build. [Connect on LinkedIn ↗](https://www.linkedin.com/in/arwind-kalai-570b062b0/)

## Building on Hermes Agent

I run my own setup on top of [Hermes Agent](https://hermes-agent.nousresearch.com/). One problem with a quiet assistant is that it’s hard to tell whether everything is fine or a scheduled job has stopped running.

**I built a status view.** My [dashboard changes](https://github.com/arwinkt/hermes-dashboard/pull/1/files) bring connection status, scheduled jobs and available tools into one screen. I wrote a typed TypeScript client for the gateway and added React components to an existing open-source dashboard.

**I made the work repeatable.** I put together [12 reusable skills](https://github.com/arwinkt/hermes-skills-public/tree/master/skills) for planning, debugging, code review and project memory. The [debugging workflow](https://github.com/arwinkt/hermes-skills-public/blob/master/skills/systematic-debugging/SKILL.md), for example, asks the agent to reproduce a failure before proposing a fix.

**I decide where the agent stops.** I connect tools through MCP and APIs, keep project context in Obsidian and use local models for scheduled tasks. My email workflow can prepare a reply, but a person decides whether to send it.

## Selected work

**E-commerce operations** · Past venture<br>
I built command-line tools for Shopify, shipment tracking and ad reporting. Scheduled checks flagged changes in customer acquisition costs so I could investigate before changing a campaign.

**[QUT Student Toolkit](https://github.com/arwinkt/qut-student-toolkit)** · Python, Playwright<br>
Organises a student’s own course materials into a local library with assessment reports and timestamped lecture captions. [See the sync tests](https://github.com/arwinkt/qut-student-toolkit/blob/master/tests/test_sync.py).

**[Panic Day Slideshow](https://github.com/arwinkt/panic-day-slideshow)** · Python<br>
Turns a presentation plan and supporting evidence into an offline deck, a timed script and practice questions. [Try the example plan](https://github.com/arwinkt/panic-day-slideshow/blob/main/examples/plan.json).

**Aster** · React, TypeScript, Tauri · Private prototype<br>
A local-first study planner. I’m working on making upcoming deadlines easy to see without flipping through calendar weeks.

## A problem I’d love to work on

If someone on your team spends Friday afternoon collecting numbers from five tabs to write the same report, [show me the steps](https://www.linkedin.com/in/arwind-kalai-570b062b0/). I’d start with last Friday’s report, automate one section and compare the two before anyone relies on it.
