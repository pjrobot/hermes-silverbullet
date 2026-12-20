# CLAUDE.md

A kit that gives Hermes Agent a SilverBullet space as its shared knowledge base: a Hermes
plugin (`plugin/`), the host setup that mounts the space and snapshots it (`host/`), and an
optional dashboard page (`vault/`). Read README.md first; it holds the install steps and the
host gotchas. Branches and commits follow
[git-and-secrets.md](https://git.home.peterramsay.dev/pjramsay/standards/src/branch/main/git-and-secrets.md).

## Commands

There is no build or test suite. Before committing:

```sh
shellcheck -S warning host/scripts/*.sh host/qmd/refresh.sh
python3 -c "import yaml; yaml.safe_load(open('plugin/plugin.yaml'))"
```

The install steps in README.md (`prepare-space.sh`, `docker compose up`, `hermes plugins
install`) change a live host. Run them only when asked.

## Rules

- **Forgejo push-mirrors this repo to the public GitHub repo `pjrobot/hermes-silverbullet`**,
  which is the path users install from. Keep hostnames, real paths and secrets out of it.
- **`plugin/` must stay self-contained.** It is installed as `.../plugin`, not the whole repo,
  because Hermes' install scanner read `host/` (sudo, systemd) and blocked the install as
  privilege escalation. Host-side files go in `host/`.
- **Each setting is defined in four places**: `config_schema` in `plugin/plugin.yaml`, the
  `get_config` defaults in `plugin/__init__.py`, and the settings blocks in README.md and
  plugin/README.md. Change all four together.
- **`plugin/README.md` is the Hermes Marketplace page.** The plugin catalog entry sets
  `subdir: plugin`, so the Marketplace renders that README at the pinned commit, not the
  root one. Keep it about using the plugin; link to the root README by absolute GitHub
  URL (raw HTML is dropped and links resolve inside the pinned tree).
- **`register()` must pass the capability probe** that `hermes plugins validate` and
  plugin-catalog CI run. The probe calls it with a stand-in context that has only the public
  `register_*` and `get_config` surface, so don't read undocumented context attributes such
  as `ctx.manifest`. The plugin's own name comes from `plugin.yaml` (`_NAME`).
- **`plugin/prompt.md` is a `string.Template`.** `_render` fills `${owner}`, `${notes_path}`,
  `${agent_folder}` and `${notes_skill}` with `substitute`, so a new placeholder needs a value
  there and a literal `$` must be written `$$`. HTML comments are stripped before rendering.
- **Keep the rendered prompt under `_MAX_CHARS` (2000).** Hermes drops an oversized section
  entirely, with only a log warning. It renders to about 1,000 characters today.
- **Skill names come from the directory names** under `plugin/skills/`, and `__init__.py`
  refers to `notes-vault` and `qmd-search` by name. Renaming a directory means updating it.
  The skills must also work by hand, unnamespaced (README section 2b).
- **The skills are not templated**, so they must not name `/notes` or `Hermes` as fixed
  paths: they refer to the path the prompt gives and mention the defaults only as a fallback.
- **`vault/Hermes/_index.md` is SilverBullet v2 Space Lua**, and hard-codes the default
  `Hermes` agent folder (the README's dashboard step says to replace it). Its first version was not valid Space Lua; the comment at the top
  records the rules (`index.subPages()` selects by folder, `==` for equality, `some(...)` for
  empty results).
