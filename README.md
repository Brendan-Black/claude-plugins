# claude-plugins

My [Claude Code](https://code.claude.com) plugins.

## Install

In Claude Code:

```
/plugin install brendan-black --marketplace Brendan-Black/claude-plugins
/plugin install microsoft-365-helper --marketplace Brendan-Black/claude-plugins
```

## Plugins

| Plugin | What's in it |
|---|---|
| [brendan-black](plugins/brendan-black) | My skills. So far: `/brendan-black:walk-with-me`, which works through every open question in your session and records what you decide. |
| [microsoft-365-helper](https://github.com/Brendan-Black/microsoft-365-helper) | Tags every Microsoft Teams message Claude sends with `[CLAUDE]`, so people know who wrote it, and formats it for Teams. Needs the Microsoft 365 connector. |

[walk-with-me](https://github.com/Brendan-Black/walk-with-me) is also a plugin of its own. Install one or the other, or
you'll see the command twice.

microsoft-365-helper is available only from this marketplace, not from Anthropic's plugin directory. It runs code of its
own (a mod), and the directory accepts mods only from Verified organizations.

## Updating walk-with-me

The skill is a git submodule: a pinned commit of its own repo. To move to the newest one, run this, raise `version` in the
plugin's `plugin.json`, then commit:

```
git submodule update --remote plugins/brendan-black/skills/walk-with-me
```

## Updating microsoft-365-helper

Also a submodule, but a whole plugin with its own `version`. Raise that in its repo, then run this and commit:

```
git submodule update --remote plugins/microsoft-365-helper
```

## Cloning

Clone this repo with `--recurse-submodules`. Installing needs Claude Code 2.1.295 or later, which fetches the submodule
itself.

## License

Public domain, under the [Unlicense](LICENSE).
