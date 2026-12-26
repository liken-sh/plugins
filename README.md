# liken plugins

Install guides from the [`liken` manuals](https://liken.sh/) as
Agent Skills for Claude Code or Codex. Each plugin includes the
guides for one component. Claude Code can also install the whole
catalog at once. For Codex, follow the [Codex instructions](#codex).

## Claude Code

Add the catalog, then install everything:

```sh
claude plugin marketplace add liken-sh/plugins
claude plugin install everything@liken
```

Or install one component's skills:

```sh
claude plugin install media@liken
```

Each plugin's skills are namespaced by its name, so the guide for
mapping a controller becomes `/media:mapping-a-controller`. The
plugin names are:

| Plugin | Directory |
| --- | --- |
| `liken` | [`liken/`](https://github.com/liken-sh/liken/tree/main/liken) |
| `media` | [`media-operator/`](https://github.com/liken-sh/liken/tree/main/media-operator) |
| `display` | [`display-operator/`](https://github.com/liken-sh/liken/tree/main/display-operator) |
| `audio` | [`audio-operator/`](https://github.com/liken-sh/liken/tree/main/audio-operator) |
| `bluetooth` | [`bluetooth-operator/`](https://github.com/liken-sh/liken/tree/main/bluetooth-operator) |
| `library` | [`library-operator/`](https://github.com/liken-sh/liken/tree/main/library-operator) |
| `people` | [`people-operator/`](https://github.com/liken-sh/liken/tree/main/people-operator) |
| `equipment` | [`equipment-operator/`](https://github.com/liken-sh/liken/tree/main/equipment-operator) |
| `observatory` | [`observatory-operator/`](https://github.com/liken-sh/liken/tree/main/observatory-operator) |
| `astrophotography` | [`astrophotography-operator/`](https://github.com/liken-sh/liken/tree/main/astrophotography-operator) |
| `firmware` | [`firmware-operator/`](https://github.com/liken-sh/liken/tree/main/firmware-operator) |
| `mqtt` | [`mqtt-operator/`](https://github.com/liken-sh/liken/tree/main/mqtt-operator) |
| `studio` | [`studio-operator/`](https://github.com/liken-sh/liken/tree/main/studio-operator) |
| `recording` | [`recording-operator/`](https://github.com/liken-sh/liken/tree/main/recording-operator) |
| `midi` | [`midi-operator/`](https://github.com/liken-sh/liken/tree/main/midi-operator) |
| `git-csi` | [`git-csi-driver/`](https://github.com/liken-sh/liken/tree/main/git-csi-driver) |
| `per-node` | [`per-node-csi-driver/`](https://github.com/liken-sh/liken/tree/main/per-node-csi-driver) |
| `sqlite` | [`sqlite-operator/`](https://github.com/liken-sh/liken/tree/main/sqlite-operator) |

`everything` contains no skills of its own. It depends on every plugin
above, and Claude Code installs its dependencies with it.

## Where the skills come from

To change a skill, edit the guide in the component's manual. Write
what the skill does and when to use it in the guide's `description`.
The [generator](https://github.com/liken-sh/liken/tree/main/brand/skills)
uses that description and the body of the guide to build the skill.
CI checks that the generated files in `skills/` match the guides.

See [Guides as skills](https://github.com/liken-sh/liken/blob/main/brand/plans/completed/01-guides-as-skills.md)
for the design.

## Versions

Installing or updating a plugin downloads the component's directory
from the `main` branch of [`liken`](https://github.com/liken-sh/liken).
Each entry uses a `git-subdir` source. The catalog doesn't pin a set of
versions tested together. Doing so would require a change here for
every release of `liken`.

## Codex

Codex reads the same catalog, but it does not install a plugin's
dependencies, so `everything` gives Codex no skills. Add each plugin
by name:

```sh
codex plugin marketplace add liken-sh/plugins
codex plugin add observatory@liken
codex plugin add astrophotography@liken
```

## Other agents

Any other agent that reads the
[Agent Skills](https://agentskills.io/) format can take a component's
`skills/` directory directly, for example with
`npx skills add https://github.com/liken-sh/liken/tree/main/media-operator`.
