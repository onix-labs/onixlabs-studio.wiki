# Agent surfaces, prompts and skills

What an agent can see and do inside Studio depends on **where it is docked** — its *surface* — and on
two layers the user owns: **prompt profiles**, standing text composed into every matching turn, and
the **skill library**, named instructions an agent pulls in when a task calls for them. All three
share one **scope model**. This page is the reference for all of it; the permission model the tools
run under is on [Agent access and permissions](Agent-Access-and-Permissions).

## Surfaces

A run carries an `AgentSurface` (`src/shared/api/ai/ai-tool-surface.ts`), set by the host that
mounts the agent panel. It selects the **in-app tools** the model is offered and the **instructions**
that describe them (`toolsForSurface` / `promptForSurface` in `src/shared/electron/ai/ai-sdk-stream.ts`).
Both are assembled in core and served to every harness plugin over the agent protocol's `tools`
answer, so a new surface or tool reaches Claude, Codex and the AI-SDK harness at once, with no
protocol change and no plugin release. On the Claude harness the tools appear as the `studio` MCP
server (`mcp__studio__<tool>`).

| Surface | Where | What it can act on |
| --- | --- | --- |
| `editor` | The agent panel docked in a code or markdown tab | That tab's document: read, edit, insert, replace, set language, run; edit previews when the posture asks first |
| `terminal` | The agent panel docked in a terminal tab | That terminal: read its output, type into it |
| `binary` | The agent panel docked in a binary tab | That document: read overview/bytes/selection/disassembly, patch, insert, delete, assemble |
| `api` | The agent panel docked in the API Explorer | The collections: list, create, update and send requests, set variables |
| `workspace` | The agent panel docked in a workspace or repository tab | The workspace as the user sees it — below |
| `project` | The standalone Agent tab | Nothing in-app; the model works through its own file and shell tools on the project |

Every surface also carries `ask_user`, the **workbench** tools (`open_document`, `save_document`,
`open_file` into the active well, `open_terminal`) and, on the workspace-scoped surfaces (`editor`,
`workspace`, `project`), the **run-configuration** tools. A `chat`-mode run is read-only: it keeps the
read tools and loses everything that mutates.

Every in-app tool is a **renderer capability** registered on `AiRuntime`; the main process calls it
over the bridge by name, and only registered names are reachable. A feature registers the ones for its
surface (`AgentEditorCapabilities`, `AgentTerminalCapabilities`, …); the well-based ones live in
`WorkbenchAgentCapabilities`.

### The workspace surface

Added by [#713](https://github.com/onix-labs/onixlabs-studio/issues/713). The panel docked in a
workspace or repository tab used to run as `editor` with no owning tab, so the model was never told it
stood in a workspace and its edit tools acted on whatever document happened to be focused. It now has
a surface of its own, built on one rule: **it offers what the user sees from the Solution Explorer,
and nothing that depends on what happens to be focused.** There are no edit tools — a workspace
conversation has no document of its own; the model changes files with its own file tools and the IDE
follows.

| Group | Tools | Notes |
| --- | --- | --- |
| See the well | `read_active_document`, `list_open_documents` | What the user is looking at; what is open, which is active, which is unsaved |
| Show a change | `open_diff` | Working tree against HEAD, into the well through the same opener the source-control sidebar uses. A file the repository does not report as changed is refused with the reason |
| Source control | `read_source_control_status` | Branch, upstream tracking, staged/unstaged/conflicted — from the tab's bound repository, so worktree-aware, and available to a harness with no shell |
| Terminals | `open_terminal`, `list_terminals`, `read_terminal_output`, `write_terminal_input` | `open_terminal` here lands in the workspace's own terminal panel and returns an id; the read and write take that id (a workspace agent has no owning terminal). Writing is gated |
| The tree | `create_file`, `create_folder`, `rename_path`, `delete_path`, `reveal_in_explorer` | The Explorer's own operations, so it reflects them at once; a created file opens in the well; a delete goes to the trash where the platform allows and says which happened. The mutations are gated, and **refused before the renderer is asked** when the target leaves the run's write confinement (workspace root + allowed write paths, minus denied paths) — the same rule the Claude harness applies to its own `Write`/`Edit` |

Everything a workspace tab exposes to the agent goes through the **well** it publishes
(`ActiveWorkspace.setWell`, `src/shared/angular/services/workspace/active-workspace.ts`): a set of
handlers the `DirectoryView` supplies from its tab-scoped `Documents`, `Repository`, `DiffOpener` and
`TerminalSessions`. The scoped services themselves stay unreachable from the root, which is what keeps
an agent from acting on a workspace the user is not looking at.

Not offered, deliberately: git mutations (stage, commit, push) as in-app tools — a harness with a shell
does that with an audit trail, and one without should not be committing through a bridge call — and
`add_to_project`, because no project system exposes an add operation (SDK-style .NET includes by
glob; the others have nothing to bookkeep).

## The scope model

Prompt profiles and skills both apply to *some* runs, decided by two facts about a run: the
**surface** it was dispatched from, and the **language** of the document that owns it (a Monaco
identifier such as `csharp`; the code panel passes the document's language, the markdown panel passes
`markdown`, the other hosts have none). A `PromptScope` (`src/shared/api/ai/ai-prompt-scope.ts`) is a
list of surfaces and a list of languages:

- an empty surface list means every surface; an empty language list means every language;
- languages only ever match on the `editor` surface, because it is the only one with a document to
  have one — a scope naming a language and a non-editor surface matches nothing there, which is the
  honest reading rather than a silent widening;
- when several pieces of guidance match, they compose **global → surface → language**, keeping the
  user's order among equals. Language guidance stacks on top of surface guidance rather than replacing
  it: "British English in markdown" and "be terse in the editor" both apply.

In Settings the scope is one shared editor — *Applies in* (a box per surface, "leave every box
unticked to apply everywhere") and *Languages* — used by both features so they cannot drift.

## Prompt profiles

Settings › Artificial Intelligence › **Prompt Profiles** ([#300](https://github.com/onix-labs/onixlabs-studio/issues/300)).
A profile has a name, an enabled switch, a scope, and two free-form bodies:

- **System prompt** — appended *beneath* Studio's own instructions for the surface. Append-only: a
  profile can add guidance (a coding style, a house tone, a nudge for a weaker model) but never
  replaces the instructions that describe the tools the model is holding.
- **User prompt** — composed beneath each message the user sends, under a rule and a heading, so the
  model can see where the message ends. The transcript shows only what the user typed; the standing
  text is *set once, always respected*.

Profiles persist in the settings store (`ai.promptProfiles`) and are resolved in the renderer at run
start (`PromptProfiles.resolve(surface, language)` from `Agent.startRun`), then travel on the run
request as two strings — `systemPromptExtra`, `userPromptExtra` — and are applied in core:
`withSystemPromptExtra` in the instructions the `tools` answer carries, `composeUserPrompt` in the
turn envelope's `prompt`. A harness reads them inside strings it has always read, which is what spared
every published plugin a release.

⚠️ For a **live-harness** provider the system prompt is fixed when the session opens, so a profile
edited mid-conversation reaches the model on the next session, not the next turn. The user layer is
per turn.

## The skill library

Settings › Artificial Intelligence › **Skills** ([#301](https://github.com/onix-labs/onixlabs-studio/issues/301)).
Where a prompt profile is *passive and always on*, a skill is *active and pulled on demand*: larger,
occasional, task-specific guidance the model should not pay for on every turn.

**On disk.** A skill is a folder under `<userData>/skills/<name>/` holding a `SKILL.md`:

```markdown
---
name: csharp-style
description: "House style for C#. Use when writing or reviewing C#."
surfaces:
  - editor
languages:
  - csharp
enabled: true
---
# C# style

Prefer explicit types over var. …
```

`name` and `description` are the Claude Agent SDK's own layout, so a skill authored here is portable
and one written elsewhere can be dropped in (or *Import…*ed through the platform dialog). `surfaces`,
`languages` and `enabled` are Studio's; a reader that does not know them ignores them. Keys another
tool wrote survive a save. The folder name is the skill's name — the frontmatter's `name` is written
to match, and when they disagree the folder wins. Files bundled beside `SKILL.md` are listed to the
model when the skill loads, by absolute path, for its file tools to read.

**Progressive disclosure.** At run start the main process asks the library for the skills in scope
(`SkillLibrary.offer(surface, language)`: enabled, valid, scope matches). Their names and descriptions
go into the system prompt on every turn — that is what each skill costs — with the instruction to call
`load_skill` before starting a task a description fits. `load_skill` is a Studio tool like any other,
offered only when at least one skill is in scope, read-only and therefore ungated; it returns the
body and the bundled file paths, re-read from disk so an edit mid-conversation is what the next load
returns. Because it rides the tools seam it reaches every harness with one implementation, and the
load shows in the transcript as a tool call. The SDK-native `plugins`/`skills` discovery on the Claude
harness is a possible later optimisation, not something core depends on.

**Validity.** A folder whose `SKILL.md` has no description, an invalid name (lower-case letters, digits
and hyphens only — it is a path segment), or a description over 1024 characters is listed in Settings
with the problem stated, and never offered. The library re-reads the disk on every operation rather
than caching: the user edits it with other tools too, and a stale listing would say their edit did
nothing.

**Kept separate, deliberately:** the `/`-snippet library (`AgentPrompts`), which is manually invoked
into the composer. Passive-injected, agent-pulled and manually-invoked are three behaviours; a single
"agent context library" over all three is a later question once all three have been lived with.
