# oh-my-dsh-lite

A lean agent preset for [DeepSeekRuntime](https://github.com/deepseek-ai) (DSH): a
delegate-first orchestration contract, a separate worker preset for the children it spawns,
and a small tool surface. It is **pure preset data** — one `cordis.patch.yml`, no plugin
code, no host-version range of its own.

If you have looked at [oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim)
or its DSH ports, this is the same idea minus the plugin: everything that can be expressed
as preset rows is, and nothing that would need a plugin is pretended to be there.

## Two presets

| Preset id | Roster name | Order | Rows | Who runs it |
| --- | --- | --- | --- | --- |
| `lite` | Lite | 20 | 15 | the session you talk to |
| `lite-sub` | Lite Sub | 90 | 12 | every child it spawns |

`lite` is `standard` with plan mode, goal tracking, the scheduler, the Cordis/dev entry,
the document tools and `present` cut out, plus a persona prefix that states the working
contract. `lite-sub` is what children get: a smaller surface and a report contract instead
of an orchestration contract.

## What the contract actually says

The persona prefix in [`cordis.patch.yml`](cordis.patch.yml) is the whole idea; the rest is
plumbing. In short:

- **Delegate by default, work directly when cheaper.** Parallelizable, context-heavy,
  mechanically bounded or independently verifiable work goes to a child. One or two tool
  calls, or anything that needs this conversation's live state, stays with you.
- **Six roles, stated in the brief's first line:** `explorer` (read-only reconnaissance),
  `oracle` (judgement and root cause), `reviewer` (verification gate), `designer` (UI/UX),
  `fixer` (bounded implementation), `librarian` (external research with URLs).
- **Concurrency:** independent children in one message, normally two to four, distinct scopes.
  Children cannot delegate further — a brief that needs decomposition is yours to plan.
- **Accepting results:** a child's report is a claim with evidence, not a fact. Check the
  anchors it cites with the cheapest read that settles it, and resolve disagreements yourself
  before reporting anything.
- **Review gate:** work that ends in a commit, a push or a deploy needs a second pair of eyes —
  the diff range, the real verification commands and their output, and an explicit pass or a
  numbered list of blocking defects. Scratch files and throwaway probes are exempt.
- **Economy:** small diffs, existing patterns, no narration of delegation mechanics.

## Cut from `standard`

| Removed | Why |
| --- | --- |
| plan mode | a todo list covers most of it without the extra mode |
| goal tracking | long-lived objectives are a separate workflow |
| scheduler | untouched in day-to-day work, and it is another surface to reason about |
| Cordis / dev entry | only needed when you develop DSH itself |
| document tools | `present` and friends are for deliverables, not for code work |
| `present` | same |

Everything else — file tools, jobs, skills, web, todo, compaction, subagents, ask-user,
plugin-manager — is upstream `standard`.

## The worker preset

`lite` sets this on both delegation tools:

```yaml
- id: tool-subagent
  config:
    provider: spawn
    toolName: subagent
    modelSelection: true
    modelDiscovery: true
    maxDepth: 1
    agentPreset: lite-sub
    allowedAgentPresets:
      - lite-sub
```

Two details that cost real debugging time if you get them wrong:

1. `agentPreset` must also appear in `allowedAgentPresets`; the tool throws
   `tool-subagent: agentPreset must be included in allowedAgentPresets` otherwise.
2. `agentPreset` is spawn-only. `subagent_fork` inherits the parent's preset, so the only
   thing that bounds a fork is `maxDepth`.

Why a separate preset instead of telling children "do not delegate"? Because instructions are
polite, structure is not. `lite-sub` has no delegation rows, no `ask-user`, no
plugin-manager and no workflow engine, so a child cannot spawn grandchildren, cannot stall
waiting on a human, and cannot install code — regardless of what its brief says.

The child's persona is a report contract: every claim needs an anchor (path with line number,
the exact command with its real exit status, or a URL); no invented identifiers or hashes;
touch only what the brief names; run the check you claim; report unverified things as
unverified; and do not commit, push, deploy or install unless explicitly asked.

## Prerequisites

Two plugins are **required**, not optional — the patch references them by name and does not
degrade gracefully without them:

| Plugin | What the patch needs from it | Without it |
| --- | --- | --- |
| `dsh-ops` | the `ops-integration` row in both presets (`ops_bash`, `ops_glob`, `ops_grep`, `ops_discover_tools`) | the row cannot resolve, the preset does not mount |
| `billion-context` | the `biliBasicCompactionPolicy` service that both preset rows `inject` | a preset row waiting on a service that never arrives stays unmounted |

```bash
dsh plugin --profile <name> add dsh-ops
dsh plugin --profile <name> add billion-context
```

Using official shell tools instead of dsh-ops, or stock compaction instead of
billion-context, means forking this patch and editing the two rows — the row names are
`ops-integration` and the `inject` lines on `preset-lite` / `preset-lite-sub`.

## Install

The prerequisites must already be in the profile. Then mount this bundle — a profile mounts a
bundle in two places: the package resolves from the profile's `node_modules`, and its name is
listed in `dsh.profile.bundles`. A patch-only bundle needs no row of its own in
`cordis.patch.yml`.

```bash
# 1. keep one checkout; the profile points at it, so a later git pull is the update
git clone https://github.com/Redstix/oh-my-dsh-lite.git ~/oh-my-dsh-lite

# 2. link it into the profile (symlink anywhere, junction on Windows)
ln -s ~/oh-my-dsh-lite ~/.dsh/profiles/default/node_modules/oh-my-dsh-lite
# Windows: cmd /c mklink /J "%USERPROFILE%\.dsh\profiles\default\node_modules\oh-my-dsh-lite" "%USERPROFILE%\oh-my-dsh-lite"
```

```jsonc
// 3. ~/.dsh/profiles/default/package.json
{
  "dependencies": {
    "oh-my-dsh-lite": "link:/home/you/oh-my-dsh-lite"
  },
  "dsh": {
    "profile": {
      "bundles": ["oh-my-dsh-lite"]
    }
  }
}
```

Keep the bundles already listed and append this one. Pointing at the checkout rather than
copying files is deliberate: `git pull` then updates what the profile runs. If your DSH build
exposes `plugin_manager.install_bundle` and it accepts a path or a git URL, that writes both
entries for you.

Restart DSH: bundle patches are assembled by the loader at startup, so editing one does not
hot-reload. `Lite` and `Lite Sub` then show up in the preset roster.

To make `lite` the default for new sessions, point the preset registry at it:

```yaml
- id: agent-preset-registry
  config:
    default: lite
    selectedDefault: lite
```

`selectedDefault` is the field the roster honours first; `default` is the fallback. Sessions
that already exist keep the preset they started with.

## Limitations

Stated plainly, because they are the honest gap to the plugin-based ports:

- **Roles are prompt labels, not tools.** DSH has no per-role tool allowlist; `explorer` being
  read-only is a sentence in a brief, not a sandbox.
- **No role-to-model mapping.** `modelSelection: true` means you can pick a model per child;
  nothing pre-assigns one per role.
- **The review gate is discipline, not a gate.** Nothing blocks a commit that skipped it.
- **Pinned to the current preset row schema.** Built against the `@deepseek-ai/dsh-agent-preset`
  row shape of the 0.3.0-rc line; a schema change means editing YAML, which is the whole
  surface area here.

## Prior art

The composition is derived from upstream `standard`; the contract is modelled on
[oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim) (MIT) and
[oh-my-dsh-slim](https://github.com/ninipa/oh-my-dsh-slim), neither of which this shares code
with — only ideas, which is what a preset is for.

## License

MIT. See [LICENSE](LICENSE).
