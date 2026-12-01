---
name: picked
description: Use when the user wants customers, leads, prospects or a list of local businesses to sell to; asks who needs what they sell, which companies are hiring, running ads, getting bad reviews or have an outdated website; or wants a call list with the owner, a direct phone and a first message.
---

# Picked: find the customers who need what you sell

Picked reads every local business on Google Maps and their own websites and keeps only the ones that
show they need what the user sells. Each Pick comes with the proof (a line quoted word for word), why
now, the owner when named, a direct phone, the best time to call and a first message. It never sends
anything for the user.

Runs on the Picked MCP server: https://picked.to/api/mcp (OAuth sign in, or `Authorization: Bearer pk_...`).
Not connected yet: https://picked.to/llms.txt says how, for every kind of agent.

## The run

1. **What they sell.** `list_projects`. None: ask for their website or one line about what they sell and
   to whom, then `add_project`.
2. **Who and where.** Turn their ask into one plain sentence: the kind of business, the place, and what
   would show they need it. "Plumbers around Austin, TX with an outdated website." Keep their words.
3. **No plan yet?** `try_free` with their offer and ask: 10 Picks in about a minute, 3 open, free.
4. **With a plan.** Say what will run and how many Picks it may use, wait for a yes, then
   `find_customers` with `confirm: true`. 50 is a good first size.
5. **Wait.** `get_search` about every 20 seconds. Tell the user it takes about 3 minutes for 50.
6. **Hand back.** Show the table `get_search` returns as is, with the CSV and Open in Picked links.
   Then the three you would call first and why, each in one line, quoting their proof.

## Rules

- Never start a search or a top up without a clear yes.
- Never contact a business for the user. Picked finds; the human sends.
- Quote proof as Picked gives it. Do not invent facts about a business.
