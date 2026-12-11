# Skill catalogue

What the bootstrap may recommend, after the interview. Propose an entry only
when the answers justify it, with the one-line reason from the interview. The human
installs what they accept.

**An entry exists only when the thing is installable today.** Never add one for a
skill that is planned.

## Entries

### `system-of-record`: this convention, for every clone

- **Offer when:** always. The human installed it for their own machine. Installing it at
  project scope means a second machine, a collaborator or a fresh clone loads the
  convention too.
- **Where:** wherever the human installed it from: Anthropic's plugin directory once it is
  listed there, otherwise the `agent-record` marketplace (`alvaro-francisco-gil/agent-record`).

### `plans-lifecycle`: work in progress, in files

- **Offer when:** the interview surfaced work that runs over weeks: a conversion, an
  application process, a dispute, a registration. Plans live in
  `docs/plans/{ideas,ready,ongoing}/` and the next session starts from them.
- **Where:** Anthropic's plugin directory, as `plans-lifecycle@anthropic-plugin-directory`.

### The obligations register: not a plugin, an asset of this skill

- **Offer when:** the interview surfaced a date that costs something when missed: a
  filing, a renewal, an inspection, an expiry.
- **Install:** scaffold step *The obligations register* in `SKILL.md`. Nothing to
  install, two files to copy.

## How the human installs a plugin entry

You recommend; the human installs. Give them the plugin's name, the reason from the
interview, and the line to run. Do not run it for them, and do not add a marketplace to
their settings.

**Claude Code**, from the repo root, for an entry listed in Anthropic's plugin directory:

```bash
claude plugin install <plugin>@anthropic-plugin-directory --scope project
```

That writes `enabledPlugins` to `.claude/settings.json`, and a fresh clone on another
machine loads the same plugin from the directory. Commit `.claude/settings.json`. It holds
no secrets.

An entry not yet in the directory: tell the human the plugin's name and the marketplace
line below it, and let them choose whether to add that marketplace.

**Other agents:** tell the human the plugin name and where it lives, and point them to that
marketplace's README. Never copy a skill's files into the repo by hand when a plugin install
exists. The copy stops receiving fixes.
