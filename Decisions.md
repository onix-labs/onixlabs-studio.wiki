# Decisions

Records of decisions that shaped Studio, kept so the next person does not re-litigate them without
knowing why they were made. Each page states the decision, the alternatives that were rejected, and
the reasoning. Newer decisions first.

| Date       | Decision                                                                                                                        | Page                                                            |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| 2026-10-29 | Agent permission model: every permission on Allowed / Ask / Denied, unsandboxed shell as its own permission, Prompt All / Custom / Allow All, where each control lives | [Agent permission model](Decision-Agent-Permission-Model) |
| 2026-09-08 | Core defines, plugins provide: the plugin boundary, the test for a contribution point, and what deliberately stays in core | [Core defines, plugins provide](Decision-Core-Defines-Plugins-Provide) |
| 2026-09-03 | Code generation views: what the three-axis spike proved, the `CodeListing` contract, and the ahead-of-time re-scope                    | [Code generation views](Decision-Code-Generation-Views)         |
| 2026-09-02 | Modern UI chrome: squircle corners stay (cleared by measurement); interactive controls carry no hover drop shadows                | [Modern UI chrome](Decision-Modern-UI-Chrome)                   |
| 2026-08-29 | Governance and versioning: PR-only branches, admin-only merge, CalVer, a release branch, the wiki as documentation home, no CLA | [Governance and versioning](Decision-Governance-and-Versioning) |
| 2026-07-21 | Persistent, always-live agent sessions: two provider shapes behind one `AgentSession` seam                                      | [Live agent sessions](Decision-Live-Sessions)                   |

Smaller rulings live where they apply: the control-atom rule and its sanctioned exception are on
[Conventions](Conventions#control-atoms), the write-confinement hard boundary on
[Agent access and permissions](Agent-Access-and-Permissions), and the modal-windows and multi-window
rulings on [Runtime seams](Runtime-Seams).

To add a decision: write `Decision-<Short-Name>`, link it here, and note the date.
