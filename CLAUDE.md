# Agent brief for `@jterrazz/broadcast`

**Read [the constitution](CONSTITUTION.md) first.** It says what the maintainer expects of this project, and it wins
over the code and every other page. Never edit it: when a task goes against it, stop and ask.

Define an announcement once, send it to every channel that implements the port; today, that is App Store In-App Events. This file **routes**; it does not restate what the corpus already says.

## Where knowledge lives (route here first)

The corpus is `docs/` + `README.md`, mapped by `docs/README.md`. Decisions this package alone took are in `docs/decisions/`. Do not duplicate it: link to it.

| Working on                                               | Read                                       |
| -------------------------------------------------------- | ------------------------------------------ |
| the ports/core/adapters layers, the fan-out, the barrel  | `docs/concepts/architecture.md`            |
| the commands, the configuration, where a new file goes   | `docs/guides/develop.md`                   |
| the specs, the declared App Store Connect, the mutations | `docs/guides/test.md`                      |
| a new channel, in a consumer or in this package          | `docs/guides/write-a-channel.md`           |
| the release, and who is allowed to cut one               | `docs/guides/release.md`                   |
| the Apple channel: its credentials and a first event     | `docs/guides/announce-on-the-app-store.md` |
| the Apple channel: calls, mapping, errors, limits        | `docs/reference/apple-app-store.md`        |

The manual is cut by its reader's need (`guides/`, `concepts/`, `reference/`), the shape every repository of the ecosystem keeps, and `typescript check` refuses a tree that breaks it (the Docs (layout) pass).

One Claude Code skill routes into this corpus: `skills/studio-broadcast/`. It does not restate the corpus; it routes into it.

## Setup and commands

The commands (`make install`, which is `npm ci` and never a plain `npm install`, since that can rewrite the lockfile, then `make build`, `make lint`, `make fix`, `make test`, `make mutation` and `make check`) and what each runs are [Develop § The commands](docs/guides/develop.md#the-commands)'s.

## Standing rule

A new or changed export reaches `README.md`, the relevant `docs/` page and the `skills/studio-broadcast/` skill in the same change. None of the three is generated, so nothing else catches a stale one ([Develop § What a change owes](docs/guides/develop.md#what-a-change-owes)).
