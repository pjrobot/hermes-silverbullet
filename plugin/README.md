# SilverBullet for Hermes

Give Hermes a knowledge base you can read. This plugin points the agent at a
[SilverBullet](https://silverbullet.md) space: a folder of plain Markdown files
that the agent edits with its ordinary file tools, and that you watch update
live in SilverBullet, in a browser or on your phone.

It is not a memory provider, and it works alongside one. Memory holds what the
agent remembers about you. The vault holds reference material you both read and
edit: decisions and their reasons, a gotcha that took an hour to diagnose, a
measurement.

## What it adds

- **An always-on prompt section.** It tells the agent to capture durable
  knowledge in the vault without being asked, and to always say in the chat
  what it wrote and where. It has to be always on: capture matters most in
  sessions where notes are not the topic, which is when an on-demand skill
  would never load.
- **Two skills.** `hermes-silverbullet:notes-vault` covers how to write notes
  (frontmatter, links, adding to an existing page rather than starting a
  parallel one). `hermes-silverbullet:qmd-search` covers optional search through a
  [qmd](https://github.com/tobi/qmd) MCP server.

It registers no tools, hooks or middleware.

## Before you install

The plugin only tells the agent where the vault is and how to use it. The vault
itself has to be set up on the host first: SilverBullet running, the space
mounted where the agent's file tools can write, as the same uid as SilverBullet.
The [full README](https://github.com/pjrobot/hermes-silverbullet#install) has
the steps, and its
[Gotchas](https://github.com/pjrobot/hermes-silverbullet#gotchas) section lists
what goes wrong with Docker, ownership and Hermes' write limits.

Needs Hermes 0.21.6 or newer.

## Install

```bash
hermes plugins install hermes-silverbullet --enable
```

Then set who the notes belong to, and anything else that differs from the
defaults, in Hermes' `config.yaml`:

```yaml
plugins:
  entries:
    hermes-silverbullet:
      settings:
        owner_name: Alex          # default "the user"
        notes_path: /notes        # where the agent sees the space
        agent_folder: Hermes      # the agent's own folder in the vault
        search_enabled: false     # true once the qmd MCP server is configured
```

Restart the gateway once after installing. After that, settings changes apply
from the next new session (`/new`).

## What it can reach

- **The plugin's code makes no network calls**, runs no commands, starts no
  processes and reads no credentials. It reads only its own files.
- **The agent writes without being asked**, and says what it wrote.
- **The agent can edit any page in the vault.** Its own folder is a convention
  for tidiness, not a boundary. Keep history: the repo's host setup snapshots
  the space with git.
- **Note contents the agent reads go to your model provider**, like any other
  file it reads.
- **Mounting the whole space exposes SilverBullet's signing key**
  (`.silverbullet.auth.json`) to the agent.
- **Search is off by default.** With `search_enabled: true` the agent calls a
  `qmd` MCP server that you run and configure yourself.

## More

The [repository](https://github.com/pjrobot/hermes-silverbullet) also holds the
host setup (mounting, ownership, git snapshots), an optional SilverBullet
dashboard page, and the reasoning behind the design. MIT licensed.
