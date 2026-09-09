# Decision: core defines, plugins provide

> Epic [#647](https://github.com/onix-labs/onixlabs-studio/issues/647), 2026-09. States the boundary
> the plugin system is built on, and — as importantly — where that boundary stops. The rulings it
> gathers were made across [#574](https://github.com/onix-labs/onixlabs-studio/issues/574) (decoders),
> [#592](https://github.com/onix-labs/onixlabs-studio/issues/592) (container engines) and #647; this
> page is where they are stated once.

## The decision

> **Core defines capabilities and speaks protocols. Plugins provide protocol implementations.**

Core owns the surface a user sees, the seam behind it, and the protocol client that talks across that
seam. A plugin supplies the thing on the far side. It never brings a surface of its own: if Studio has
no 3D-model editor, there is nothing to plug a 3D-model editor into, and the list of contribution
points grows when *Studio* grows a capability — not when a plugin wants one.

A plugin is **data, never code**. Its manifest says how to obtain a payload, how to verify it, and how
to start it; it never describes behaviour, and **nothing is executed at install time** — no install
scripts, no package manager, no build from source. That is the whole trust model, and it only holds
because there is a wire protocol on the other side of every contributable seam.

This is the line VS Code does not draw: an extension there is JavaScript executed inside the host,
calling host APIs directly. That is "code as the contribution", and it is deliberately refused here.

## What a plugin actually is

A plugin's payload is code — pyright is a quarter of a million lines of it. What matters is *where it
runs*:

| Layer                  | What it is                                  | Whose code runs in Studio's process |
| ---------------------- | ------------------------------------------- | ----------------------------------- |
| Manifest               | Declarative: obtain, verify, start           | None                                |
| Payload                | A separate program on the far end of a pipe  | None                                |
| Protocol client (core) | Turns wire messages into UI                  | Core's                              |

So a plugin is not code Studio runs. It is a program Studio launches and talks to, and the manifest is
the launch instructions. Everything the payload can do is bounded by a protocol whose whole vocabulary
core already defines.

## The test for a proposed contribution point

1. **Does Studio already own a surface for it?** No → not pluggable; there is nothing to plug into.
2. **Is there a seam behind it that more than one implementation could fill?** No → the surface *is*
   the capability, and it stays core (markdown rendering, the code editor, the terminal).
3. **Is there a protocol behind that seam** — a separate process spoken to over a wire? No → it stays
   core until one exists. Inventing one is not a plugin-system task.

## Where that lands today

**Five contribution points**, and core ships no implementation of any of them:

| Point             | Surface            | Protocol                            |
| ----------------- | ------------------ | ----------------------------------- |
| Language servers  | The editor         | LSP                                 |
| Debug adapters    | The debug panel    | DAP                                 |
| Decoders          | The binary editor  | A line-delimited JSON protocol      |
| Container engines | The Containers tab | The Docker Engine API over a socket |
| Agent harnesses   | The agent surfaces | The agent protocol, which Studio defines |

**Deliberately not contribution points**, and not for want of tidiness: project systems, package
managers, forges and source control are all provider-shaped seams behind first-party surfaces, but each
is an in-process TypeScript interface with behavioural methods. Only executable plugin code could
implement one, which is exactly what the manifest design refuses. They stay core **until a concrete
second implementation exists and someone wants it** — a GitLab forge request is the moment to build a
forge registry, not before. Purity alone is not a reason.

### Agent harnesses were on that list, and are not any more

⚠️ **This page said the opposite in September 2026, and the reversal is the interesting part.**

Agent harnesses — the CLI-backed runtimes behind Claude and Codex — were assessed against the test above
and failed question 3. There *are* child processes, but core does not speak to them: the vendor SDK runs
**inside Studio's own process** and owns the wire. The Claude SDK is in-process and drives its own
bundled CLI; the Codex SDK spawns `codex exec --experimental-json` and parses the stream itself. Three
harnesses, three private vocabularies, none standardised. On that reading the conclusion was that
harnesses stay core until somebody publishes a protocol.

The ruling
([#653](https://github.com/onix-labs/onixlabs-studio/issues/653), 2026-09-09) is that **Studio defines
the protocol rather than waiting for one.** The reasoning that closed the question had smuggled in an
assumption: that question 3 asks whether a protocol *exists*, when what it asks is whether one is
possible without inventing behaviour. A harness is a program that takes a turn and streams events —
that is protocol-shaped whether or not a standard body has said so, and an adapter wrapping a vendor SDK
is the same relationship `rust-analyzer` has to LSP.

So the rule stands with one word sharpened. *"Inventing a protocol is not a plugin-system task"* remains
true for a seam whose behaviour cannot be described — an in-process interface with behavioural methods.
It is **not** a reason to refuse a seam that is already a conversation, merely because someone else's
library is currently having it.

## What stays in core, and why

Some first-party components are described in code rather than as data. That list is deliberately short,
and each entry is there because *resolving* it is a computation rather than a description:

| Component                  | The computation                                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| gopls                      | Built from source with the user's own Go toolchain.                                                                                                                |
| Roslyn                     | Derives its `solution/open` start-up traffic from the workspace.                                                                                                    |
| typescript-language-server | Points at the bundled compiler *only* when the workspace has none of its own; doing it unconditionally would make the editor disagree with the project's own `tsc`. |
| jdtls                      | Globs a version-stamped launcher jar out of its payload and computes a per-workspace data directory.                                                               |
| kotlin-language-server     | Needs `JAVA_HOME` set from the runtime *Studio detected*.                                                                                                          |

The last two point at the general rule: **a manifest may declare a prerequisite, it may not teach
Studio to detect one.** That is why `requires` is a closed list of runtimes. Detection is code.

This list is not expected to get much shorter. It is where description stops and execution begins.

## What this bought

The user-facing goal — carry only the features you use — was already most of the way there before this
epic, because everything installs on demand. A fresh installation ships no language server, no
debugger, no decoder and no container engine. What #647 added is consistency: the delivery model is now
the same for every implementation, and the exceptions are written down rather than implied.

## Related

- [Plugins](Plugins) — the manifest, provisioning, the curated catalogue, and how to verify it.
- [Container engines](Container-Engines) — the fourth point, and the epic that proved an unkeyed slot.
- [Runtime seams](Runtime-Seams) — the seams core owns.
