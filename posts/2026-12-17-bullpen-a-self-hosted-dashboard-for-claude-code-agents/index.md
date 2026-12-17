---
title: "Bullpen: A Self-Hosted Dashboard for Claude Code Agents"
---

Back in September I was at [Rails World 2026](https://rubyonrails.org/world) in Austin. While I was there, I was learning about all the different ways people were using AI for various things.

That got me thinking it would be really helpful to have an agent dashboard. A place where I could keep a bunch of agents organized and trigger each one however made sense for it: on a schedule, from a webhook coming in, or manually. Basically, agents with all sorts of flexibility in how they run, either on demand or continuously, and one spot to see what they did.

So I built it. [Bullpen](https://github.com/bradymholt/bullpen) is a self-hosted dashboard for a roster of [Claude Code](https://claude.com/product/claude-code) agents, built with Claude Code (using Opus) doing most of the typing. You define an agent once, then run it by hand, on a cron, when a URL changes, or from a webhook, and watch it work live.

![Bullpen dashboard with a space's agents, recent runs, and what needs attention](dashboard.png)

Agents run through the [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk), which drives the real `claude` binary. That means it works with a regular Claude subscription, no API key required, and agents get the same skills, `CLAUDE.md` and MCP servers I already use day to day.

## Agents and runs

An **agent** is a saved definition: a prompt, a model, a permission mode, allowed tools, MCP servers and environment variables. A **run** is one execution of an agent. Agents are grouped into **spaces**, which can share a webhook URL and environment variables.

Some agents work on code and some don't, so each agent picks the kind of workspace it runs in:

- **Fresh directory:** a new empty folder for every run, cleaned up afterwards.
- **Scratch directory:** one folder the agent reuses, so it can keep notes or caches between runs. Good for agents that never touch code.
- **Existing directory:** a folder you name, like a real checkout, edited in place.
- **Git clone:** a fresh clone on its own branch for every run. When the run is done, I can review the diff, then commit, push and open a PR right from the run page.

Every run streams live: the agent's messages, each tool call, and its output. If I close the tab or the server restarts, reconnecting replays the run from its event log, so nothing gets lost. There's also a reply box at the bottom to nudge a run along.

![A run in progress, showing the agent's messages, tool calls and output as they stream in](run-view.png)

## Triggers

Each agent has one trigger:

- **Manual:** start it from the dashboard.
- **Schedule:** a cron expression with its own timezone.
- **Poll:** fetch a URL on a cron and only run when the response changes. You can narrow it to a path in the JSON, like `data.status`, so fields that change on every request don't set it off. This one needs nothing to reach Bullpen from the outside.
- **Webhook:** run when something calls the agent's URL.

Webhooks were the most fun to get right. Bullpen verifies each sender the way that sender actually signs its requests: GitHub, Slack, Asana, GroupMe, Telegram, or a plain token. You can filter which deliveries actually start a run, like only `pull_request` events, or only when a field in the body matches. There's also a **delay** with a **merge key**, so a burst of deliveries about the same pull request turns into one run instead of five. Every delivery is logged, including the ones that were dropped and why, and a **Test fire** button sends a correctly signed request so you can try it without waiting on the real sender.

![The agent editor's webhook trigger settings](agent-editor.png)

Telegram gets some extra love. Bullpen shows *typing…* while the agent works and can post the agent's final message (and any files it produced) back to the chat. That makes it easy to set up a little personal assistant bot backed by Claude Code.

## Permissions

An agent running unattended can't stop and ask me before every command, so each agent picks a permission mode. The default, **Auto**, has a classifier rule on each tool call without prompting, which is what a cron or webhook run needs. **Manual** pauses on each tool call until I allow or deny it from the dashboard, and there are modes for accept edits, plan only, and locked down to an allow list.

When an agent is waiting on an approval, it shows up under **Needs you** on the dashboard. **Always allow** on a prompt adds the narrowest matching rule to the agent, like `Bash(gh pr:*)`, so later runs don't ask again. An approval nobody answers gets denied after 15 minutes, so a forgotten prompt can't wedge an agent forever.

## Running it

Locally, it's just:

```bash
git clone https://github.com/bradymholt/bullpen
cd bullpen
npm install
npm run dev
```

Then open `http://localhost:5173`. If you already use Claude Code on that machine, Bullpen picks up your existing login and config, so there's nothing to set up.

For something that runs all the time, I deploy it to a server with [Kamal](https://kamal-deploy.org). CI builds the Docker image for both amd64 and arm64, so a Raspberry Pi works as well as a VPS. The dashboard has no login of its own, so it isn't exposed publicly. You reach it over an SSH tunnel or [Tailscale](https://tailscale.com), and Tailscale Funnel can make only the webhook endpoint public so senders like GitHub can reach it. The [README](https://github.com/bradymholt/bullpen#deploying-to-a-server) has the full setup.

## Try it

The code is on GitHub at [bradymholt/bullpen](https://github.com/bradymholt/bullpen), and [Using bullpen](https://github.com/bradymholt/bullpen/blob/main/docs/using-bullpen.md) covers setting up agents, triggers, permissions and MCP servers in detail. It's been a fun way to put Claude Code to work on the jobs I don't need to babysit.
