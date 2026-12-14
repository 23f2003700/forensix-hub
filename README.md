# Forensix team hub

A small web app for Team 02: every member has a box with their tasks, updates and doubts, plus a live activity feed, @mentions and replies.

- **Live page:** https://23f2003700.github.io/forensix-hub/
- **Preview without signing in:** https://23f2003700.github.io/forensix-hub/?demo=1 (sample data, nothing saved)

## How it saves

There is no separate server or database. Every post is a GitHub Issue in the team's **private** repository `23f2003700/Forensix`:

| In the hub | On GitHub |
|---|---|
| Update | Issue with label `hub:update` |
| Doubt (open / resolved) | Issue with label `hub:doubt` (open / closed) |
| Task (to do / done) | Issue with label `hub:task` (open / closed); the owner is stored in the issue and assigned |
| Reply / answer | Issue comment |
| @mention | GitHub emails the person |

Members, roles and starter tasks come from `hub/team.json` in the private repository. This public repository holds only the page code: no names, no data.

## Signing in

1. Accept the collaborator invite to `23f2003700/Forensix` (check your GitHub email).
2. Create a classic personal access token with the **repo** scope: https://github.com/settings/tokens/new?scopes=repo&description=Forensix%20Hub
3. Open the hub and paste the token. It is stored only in your browser and sent only to `api.github.com`. "Sign out" deletes it.

## One-time setup (repository owner)

After signing in, the owner sees **Set up the hub**. It creates the three labels and the starter tasks from `hub/team.json`, under the owner's own account.

## Using another data repository

Add `?repo=owner/name` to the page address.
