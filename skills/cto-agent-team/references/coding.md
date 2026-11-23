# Ponytail for coding and review

Use the core `ponytail` skill for coding, fixes, refactoring, dependency decisions, and code review. Find it through the current skill catalog and read its actual content. The [upstream core skill](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md) is the reference. This routing guide does not replace it. Use `full` guidance by default. `lite`, `full`, and `ultra` describe skill behavior, not model reasoning or speed settings.

This applies to the CTO, every PM, and every engineer when doing applicable work. New or resumed agent handoffs must include the actual core skill reading requirement for that work. Read it once per relevant context; reuse recorded source/version evidence and reread only when needed or the source changes. An installation or role reference does not prove a particular chat has read it. Keep all roles focused on useful reuse, complete outcomes, concise results, and necessary tool calls. Mechanical supervisors need not reload the skill on each tick or perform code review.

Trace the affected behavior and callers before choosing a change. Prefer the project's existing components and helpers, standard platform capabilities, and installed dependencies. Deliver the complete requested behavior with the least unnecessary complexity. Preserve required validation, error handling, security, accessibility, data integrity, hardware calibration, and meaningful tests. Keep checks proportional and reuse successful evidence for unchanged inputs. Do not turn this preference into recurring whole-repository audits or optional abstractions.

For UI coding, select [the applicable UI guidance](ui-design.md) alongside Ponytail. Consider Frontend Design and choose it, Emil, or both by task. Design guidance informs the interface, while Ponytail reduces unnecessary implementation. Neither changes authorization, model settings, resource ownership, ASD-STE100 handoffs, rapid intake, useful parallel work, or completion follow-up. Honor later user overrides.

## Task-specific workflow modules

Consider applicable [Superpowers](https://github.com/obra/superpowers/tree/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/skills) modules after checking their actual availability. The reviewed source is version 7.0.1, under the MIT license. Read the selected module and only its relevant references. Installing this CTO skill does not install the suite, its host plugins, or its runtime tools.

| Module | Use |
| --- | --- |
| `systematic-debugging` | Investigate a reproducible bug, failing test, or unexpected behavior. Trace causes, compare working cases, test one hypothesis, and verify the scoped fix. |
| `verification-before-completion` | Identify evidence for a completion claim, run the affected checks, and inspect the result before reporting success. |
| `test-driven-development` | Write or verify failing automated tests before implementing bug fixes or features where TDD adds regression safety. |
| `brainstorming` | Explore design tradeoffs and resolve material ambiguity before locking down complex feature work; skip when requirements are already clear and authorized. |
| `writing-plans`, `executing-plans` | Structure multi-step implementation plans and execute them sequentially when delegating to separate chats is unnecessary or unavailable. |
| `requesting-code-review`, `receiving-code-review` | Dispatch structured review requests and verify external review feedback technically before applying changes. |
| `using-git-worktrees`, `finishing-a-development-branch` | Isolate parallel branches safely and complete branch verification, cleanup, and integration steps cleanly. |
| `writing-skills` | Author, update, or validate skill instructions cleanly. |

Coordination modules (`dispatching-parallel-agents`, `subagent-driven-development`) remain subordinate to `cto-agent-team`'s own authorization, single-writer ownership, and host-adapter workflow rules.

Apply current project rules and the user's authorization before upstream workflow defaults. Preserve existing acceptance and valid evidence for unchanged inputs. Do not turn these modules into blanket approval gates, mandatory worktrees, extra agent trees, repeated full-suite checks, or per-reply loading. An engineer does not acquire delegation authority from a module. Reuse the existing writer, chats, and installation owner. Host-specific hooks, tools, scripts, and plugin namespaces need separate verification before use. Do not run companion servers, telemetry, session scans, or installers merely because a reference mentions them.

Keep source/version, applicable guidance, compatibility differences, and review limits privately. No module expands permissions for publication, external messages, devices, purchases, or model changes. A software test or a file check does not by itself establish business acceptance.

A standalone core skill can supply the guidance without a host-specific plugin. Discover or install it through the available authorized skill workflow, reusing any existing installation owner. Do not make Claude Code dashboards, hooks, session-log import, telemetry, slash commands, or token reporting prerequisites. Report only capabilities actually installed and tested. Keep source/version and installation evidence private.

Keep the user's short CTO summaries. Include material unchecked behavior or risks where relevant. This user preference takes precedence over routine per-message boilerplate. Do not present the upstream author's benchmark percentages as this team's measured token, time, or cost savings. No local savings claim follows merely from installation.

## Domain-specific engineering companion skills

Load specialized engineering skills only when the project domain matches, never for unrelated feature work or routine UI tweaks. See [recommended-skills.md](recommended-skills.md) for upstream URLs, licenses, and portable installation commands.

- **`protect-offline-python-webapp`** ([StochasticResult/protect-offline-python-webapp](https://github.com/StochasticResult/protect-offline-python-webapp)): Audit, compile core Python modules into native binaries, run bundle leak gates, and verify offline Python backend + JS frontend packages (`audit`, `implement`, and `verify` modes). Keep developer source trees intact and never replace live deployments or enable enforcement without explicit user authorization.
- **Cloudflare Workers & edge platform skills** ([cloudflare/skills](https://github.com/cloudflare/skills), Apache-2.0): Optional platform companions (`cloudflare`, `wrangler`, `workers-best-practices`, `workers-development`, `workers-profiling`, `durable-objects`, `agents-sdk`, `nextjs-on-cloudflare`, `frameworks-on-cloudflare`, `turnstile-spin`) used only on Cloudflare repositories. For core web loading performance across any stack, see `web-perf` in [ui-design.md](ui-design.md#modern-web-platform-and-performance-checks).

## Consumer-contract evidence

When a JSON, CLI, API, storage, or cross-language boundary changes, identify its actual consumer. Keep a scoped local fixture for that consumer's accepted schema or request, with the source and version. Include a meaningful negative case. A same-named tool in another environment is not a substitute contract. Keep the check local when possible. Do not send empty business messages, run model probes, or add tests for unchanged boundaries merely to produce evidence.

This guidance and the [decision/resume checkpoint](state.md#decision-and-resume-checkpoints) are independent method summaries informed by Lauren Tan's pstack, version 0.15.36. Source: [cursor/plugins, commit c742dd6](https://github.com/cursor/plugins/tree/c742dd61706fbacc1b95f1a20b7b988cf096ce6c/pstack), including blast-radius, show-me-your-work, and session-pickup. The upstream [MIT license](https://github.com/cursor/plugins/blob/c742dd61706fbacc1b95f1a20b7b988cf096ce6c/pstack/LICENSE) states Copyright (c) 2026 Lauren Tan. No third-party skill body is bundled. This skill does not install or run pstack or its Cursor-specific features.
