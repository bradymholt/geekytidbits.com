---
title: "Bullpen: A Self-Hosted Dashboard for Claude Code Agents"
---

Back in September I was at [Rails World 2026](https://rubyonrails.org/world) in Austin. While I was there, I was learning about all the different ways people were using AI for various things.

That got me thinking it would be really helpful to have an agent dashboard. A place where I could keep a bunch of agents organized and trigger each one however made sense for it: on a schedule, from a webhook coming in, or manually. Basically, agents with all sorts of flexibility in how they run, either on demand or continuously, and one spot to see what they did.

So I built it. [Bullpen](https://github.com/bradymholt/bullpen) is a self-hosted dashboard for a roster of [Claude Code](https://claude.com/product/claude-code) agents. You set up an agent once and then run it by hand, on a cron schedule, when a URL changes, or from a webhook, and you can watch it work as it runs.

![Bullpen dashboard with a space's agents, recent runs, and what needs attention](dashboard.png)

Agents run through the [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk), which uses the actual `claude` binary under the hood. So it works with a regular Claude subscription (no API key needed) and the agents have the same skills, `CLAUDE.md` and MCP servers I already use with Claude Code.

## Agents and runs

An agent is a prompt plus some settings: the model, permission mode, allowed tools, MCP servers and environment variables. A run is one execution of an agent. Agents are grouped into spaces, and agents in the same space can share a webhook URL and environment variables.

Each agent also has a workspace setting, which is where it does its work:

- **Fresh directory** - a new empty folder for each run that gets cleaned up afterwards.
- **Scratch directory** - one folder the agent reuses every run, so it can keep notes or files around. This works well for agents that don't work on code.
- **Existing directory** - a folder you point it at, like a checkout already on the machine.
- **Git clone** - a fresh clone of a repo on its own branch for each run. When the run finishes I can look at the diff and then commit, push and open a PR from the run page.

You can watch a run live as it goes, with the agent's messages, tool calls and their output. If you close the tab or the server restarts, the run is replayed from its event log when you come back. There's also a box at the bottom to reply to the agent while it's running.

![A run in progress, showing the agent's messages, tool calls and output as they stream in](run-view.png)

## Triggers

Each agent has one trigger:

- **Manual** - you start it from the dashboard.
- **Schedule** - a cron expression, with its own timezone.
- **Poll** - Bullpen fetches a URL on a schedule and only runs the agent when the response changes. You can point it at a specific field in the JSON, like `data.status`, so it ignores fields that change on every request. This one doesn't need Bullpen to be reachable from the internet.
- **Webhook** - the agent runs when something calls its URL.

Webhooks were the trickiest to get right. Each sender signs its requests differently, so Bullpen has verification for GitHub, Slack, Asana, GroupMe and Telegram, plus a plain token for anything else. You can filter which deliveries start a run, like only `pull_request` events from GitHub, or only when a field in the body has a certain value. There's also a delay and merge key setting, so if GitHub sends several deliveries about the same pull request within a few seconds, they turn into one run instead of several. Every delivery is logged, including the ones that got dropped and why. There's a Test fire button that sends a properly signed request too, so you can test an agent without waiting on the real sender.

![The agent editor's webhook trigger settings](agent-editor.png)

I also added a couple of Telegram-specific things. While the agent is working, the chat shows *typing…*, and Bullpen can post the agent's final message and any files it created back to the chat. With that, you can set up a personal assistant bot on Telegram that's backed by Claude Code.

## Permissions

Since agents usually run without me watching, they can't stop and ask before every command. Each agent has a permission mode. The default is Auto, where a classifier decides whether each tool call is allowed without prompting. That's what you want for agents on a schedule or a webhook. Manual pauses on each tool call until I allow or deny it from the dashboard, and there are also modes for accepting edits only, planning only, and only allowing a specific list of tools.

When an agent is waiting on an approval, it shows up under "Needs you" on the dashboard. If I click Always allow, Bullpen adds the narrowest rule that matches, like `Bash(gh pr:*)`, so the agent doesn't ask about it again. If nobody answers an approval within 15 minutes, it gets denied so the agent doesn't sit there waiting indefinitely.

## Running it

To run it locally:

```bash
git clone https://github.com/bradymholt/bullpen
cd bullpen
npm install
npm run dev
```

Then open `http://localhost:5173`. If you already use Claude Code on that machine, Bullpen uses your existing login and config, so there's nothing else to set up.

To have it running all the time, I deploy it to a server with [Kamal](https://kamal-deploy.org). CI builds the Docker image for both amd64 and arm64, so it can run on a Raspberry Pi as well as a VPS. The dashboard doesn't have its own login, so I don't expose it to the internet. I get to it over [Tailscale](https://tailscale.com) (an SSH tunnel works too), and Tailscale Funnel can make just the webhook endpoint public so GitHub and others can reach it. The [README](https://github.com/bradymholt/bullpen#deploying-to-a-server) has the full setup.

## Try it

The code is on GitHub at [bradymholt/bullpen](https://github.com/bradymholt/bullpen). The [Using bullpen](https://github.com/bradymholt/bullpen/blob/main/docs/using-bullpen.md) doc goes into more detail on setting up agents, triggers, permissions and MCP servers.
