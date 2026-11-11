# ONIXLabs Studio

**The first of its kind: an Agentic Development Environment (ADE)** — a cross-platform,
language-agnostic desktop environment built from scratch on Electron and Angular, where live AI agents
are a native primitive of the workbench rather than a chat box beside it.

This wiki is the documentation home for the project: how it is built, the rules contributions follow,
the decisions that shaped it, and how it is released. It is maintained by the repository's admins;
suggest a change by [opening an issue](https://github.com/onix-labs/onixlabs-studio/issues/new/choose).

## Start here

| If you want to…                                           | Read                                                                                                           |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Build and run Studio from source                          | [Getting started](Getting-Started)                                                                             |
| Send a pull request                                       | [Contributing](Contributing)                                                                                   |
| Fix a bug, add a feature, or write a plugin               | [Contributor guide](Contributor-Guide)                                                                         |
| Understand how the code is organised                      | [Architecture](Architecture), then [Runtime seams](Runtime-Seams)                                              |
| Write code that passes review                             | [Conventions](Conventions), [Build, test and tooling](Build-Test-and-Tooling)                                  |
| Know what an agent may do inside Studio                   | [Agent access and permissions](Agent-Access-and-Permissions), [Agent surfaces, prompts and skills](Agent-Surfaces-Prompts-and-Skills), [Agent MCP capabilities](Agent-MCP-Capabilities) |
| Write or curate a plugin (language server, debugger, decoder, container engine, AI provider) | [Plugins](Plugins)                                                                          |
| Write a package-manager plugin                            | [Package managers](Package-Managers)                                                                           |
| Add a language server, or see what each one supports      | [Adding a server](Language-Servers-Adding-a-Server), [Capability matrix](Language-Servers-Capability-Matrix)   |
| Manage a project's packages                               | [Packages](Packages)                                                                                           |
| Cut a release                                             | [Releases](Releases)                                                                                           |
| See why something is the way it is                        | [Decisions](Decisions)                                                                                         |

## For agents

If you are an AI agent working on this repository: `docs/agents.md` in the repository holds the
non-negotiable invariants and points here for everything else. Fetch a page as raw markdown from
`https://raw.githubusercontent.com/wiki/onix-labs/onixlabs-studio/<Page>.md` (for example
`.../Conventions.md`), or clone the whole wiki with
`git clone https://github.com/onix-labs/onixlabs-studio.wiki.git`.
