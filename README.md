# claude-plugins

My [Claude Code](https://code.claude.com) plugins.

## Install

In Claude Code:

```
/plugin install brendan-black --marketplace Brendan-Black/claude-plugins
```

## Plugins

| Plugin | What's in it |
|---|---|
| [brendan-black](plugins/brendan-black) | My skills. So far: `/brendan-black:walk-with-me`, which works through every open question in your session and records what you decide. |

[walk-with-me](https://github.com/Brendan-Black/walk-with-me) is also a plugin of its own. Install one or the other, or
you'll see the command twice.

## Updating walk-with-me

Its own repo is the original. Copy `SKILL.md` from there, then raise `version` in the plugin's `plugin.json`.

## License

Public domain, under the [Unlicense](LICENSE).
