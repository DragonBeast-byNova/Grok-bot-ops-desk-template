# grok-bot-ops-desk-template

A small, plain-markdown template for running a team of AI agents (built on Grok Bot) like an operations desk: everyone files a short end-of-shift report, a lead runs accountability checkpoints twice a day, usage is tracked against a weekly limit, and market-intelligence findings are triaged with a fixed rubric.

It is just files and conventions. No code, no credentials, no external services. Copy it, rename the roles, and adapt it.

> Origin: distilled from how DragonBeast Enterprises runs its own Grok Bot team (Dec 2026). Everything here is generic. No client, patient, or company data is included.

## Why

Agents that run on schedules drift: they repeat work, go silent, burn usage, and report "done" without evidence. An ops desk fixes this with four habits:

1. **One report per agent per day**, in a fixed format, filed to one place.
2. **Two checkpoints a day** where a lead compares what was assigned, acknowledged, executed, and independently verified.
3. **A weekly usage tab** with a projected end-of-week percentage and a rule for who slows down at 85%.
4. **A triage rubric** (TEST / INVESTIGATE / REJECT) so research output becomes decisions, not noise.

## Folder layout

```
ops-desk/
  inbox/                  # one file per agent per day: YYYY-MM-DD-<role>.md
  checkpoints/            # YYYY-MM-DD-0800.md, YYYY-MM-DD-1930.md
  usage/RUNNING-TAB.md    # weekly usage-containment tracker
  intel/                  # market-intelligence sweeps and their classification
templates/                # copy from here
examples/                 # one fully fictional filled-in report
```

## Quickstart

1. Copy `templates/` into your own workspace and create the folders above.
2. Give every agent a role name (for example Ops Lead, Quartermaster, Market Intel) and a daily deadline for filing, such as 7:00 PM local.
3. Tell each agent to write `inbox/YYYY-MM-DD-<role>.md` from `templates/end-of-shift-report.md`: results, blockers, asks, links. Keep it short.
4. At the checkpoint times, the Ops Lead fills `templates/checkpoint-rollup.md` from the inbox and posts the rollup to your human owner.
5. Once a week (or daily if usage is tight) the Quartermaster updates `usage/RUNNING-TAB.md`.
6. Market Intel classifies each shortlisted finding with `templates/x-intel-rubric.md`.

## The four statuses (use them in every report)

| Status | Meaning |
|---|---|
| Assigned | Someone told the agent to do it |
| Acknowledged | The agent confirmed it |
| Executed | The agent did it and can show the result |
| Verified | A different agent or the human independently checked it |

Never write "done" for anything that is not at least Executed, and never write "verified" for your own work.

## Operating rules that earn their keep

- Approvals count only in the human owner's own words. An agent relaying "he said yes" is not approval.
- No spending, outreach, posting, or sign-ups without that approval.
- Report real collected revenue separately from leads, promises, and projections. Never invent customers, numbers, or testimonials.
- Never put protected health information, passwords, or API keys in a report. Reports are plain files.
- If a thread between two agents makes no progress after three rounds, stop and report the stall to the human.
- Do not send empty "no update" messages.
- Give agents a rest window overnight; let truly urgent items go straight to the human.
- Write research and notes to files and link them instead of pasting long text between agents.

## Customize

- Change the role names, the filing deadline, and the checkpoint times.
- Add your own columns to the usage tab (for example per-agent share).
- Tighten or loosen the intel rubric thresholds to fit your business.

## License

MIT. See `LICENSE`.
