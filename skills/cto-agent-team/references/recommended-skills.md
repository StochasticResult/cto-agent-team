# Recommended companion skills

This reference catalogs general-purpose companion skills commonly installed alongside `cto-agent-team`: when to select each skill, invocation rules, upstream repositories, licenses, and portable installation commands.

Third-party skills are separate dependencies and are never bundled inside this MIT repository. Do not add proprietary workflows, internal endpoints, or machine-specific paths to this public repository.

## Quick routing matrix

| Need | Skill(s) | Routing rule & limits |
| --- | --- | --- |
| Modern web APIs, HTML/CSS, client-side JS | `modern-web-guidance` | Execute **first** before writing ad-hoc HTML/CSS or client JS (`npx -y modern-web-guidance@latest search "<2-5 word query>"` and `retrieve`). Covers dialogs/popovers, tables, dark mode, anchor positioning, container queries, view transitions, scroll-driven animations, forms/validation/autofill, accessibility, custom selects, scrollbars, CWV, sanitization, and dates/timezones. Skip for backend, infra/scripts, or trivial tooling. |
| Greenfield UI direction & hierarchy | `frontend-design` | Use for visual direction, layout structure, and typographic/color systems on new interfaces. See [ui-design.md](ui-design.md). |
| Removing AI-generated / vibecoded UI tells | `unslop` | Run audit + ordered redline passes (spacing, color, icons, copy, type, layout, details, visuals, motion). Supply explicit product direction in handoffs; gate paid external image generation and rendered story videos on user permission. See [ui-design.md](ui-design.md). |
| Component polish, Apple-style motion & UI tools | `emil-design-eng`, `apple-design`, `animation-vocabulary`, `find-animation-opportunities`, `improve-animations`, `review-animations`, `pick-ui-library`, `prototype` (`emilkowalski/skills`) | `emil-design-eng` and `apple-design` guide interaction craft and physical/interruptible motion; `animation-vocabulary` translates vague descriptions into exact motion terms; `find-animation-opportunities` and `improve-animations` are read-only audits/plans; `review-animations`, `pick-ui-library`, and `prototype` set `disable-model-invocation: true` (explicit invocation only). See [ui-design.md](ui-design.md#extended-emil-motion-and-ui-companion-skills). |
| Named motion references & curated picks | `motion-prompt` | Consult when a task benefits from numbered motion samples, timing/easing specs, or Canvas/SVG/CSS prompts. See [motion-selection.md](motion-selection.md). |
| Web loading speed & Core Web Vitals | `web-perf` (`cloudflare/skills`) | Diagnose and optimize LCP, INP, CLS, and Lighthouse performance scores on any web app. See [ui-design.md](ui-design.md#modern-web-platform-and-performance-checks). |
| Cloudflare Workers & edge platform apps | `cloudflare`, `wrangler`, `workers-best-practices`, `workers-development`, `workers-profiling`, `durable-objects`, `agents-sdk`, `nextjs-on-cloudflare`, `frameworks-on-cloudflare`, `turnstile-spin` (`cloudflare/skills`) | Load only when building or debugging Cloudflare projects; start with `cloudflare` for product choice or `52x`/`1xxx`/`403` triage. |
| Coding, fixes, refactoring, dependencies & review | `ponytail` | Read and apply with `full` guidance by default across CTO, PM, and engineer roles. See [coding.md](coding.md). |
| Debugging, planning, TDD, review & branch workflows | `obra/superpowers` (`systematic-debugging`, `verification-before-completion`, `test-driven-development`, `brainstorming`, `writing-plans`, `executing-plans`, `requesting-code-review`, `receiving-code-review`, `using-git-worktrees`, `finishing-a-development-branch`, `writing-skills`) | Read only the module needed for the task. Existing CTO authorization, single-writer ownership, and model routing still govern. See [coding.md](coding.md#task-specific-workflow-modules). |
| Offline Python + JS webapp IP hardening | `protect-offline-python-webapp` | Audit, compile core Python modules natively, inspect bundles for source/secret leaks, and verify offline packages (`audit`, `implement`, and `verify` modes). Do not trigger for routine features or ordinary UI fixes. See [coding.md](coding.md#domain-specific-engineering-companion-skills). |

## Upstream sources and licenses

| Companion | Upstream source | Upstream license | Notes |
| --- | --- | --- | --- |
| `modern-web-guidance` | [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) | Apache-2.0 | Requires Node.js >= 22 for the `npx` search/retrieve CLI (`npx -y modern-web-guidance@latest`). |
| `frontend-design` | [anthropics/skills/skills/frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Apache-2.0 | Referenced in [ui-design.md](ui-design.md). |
| `emilkowalski/skills` | [emilkowalski/skills](https://github.com/emilkowalski/skills) | MIT | Suite of 8 UI & motion skills; 3 (`review-animations`, `pick-ui-library`, `prototype`) are explicit-invocation only. |
| `unslop` | [heydamir/unslop](https://github.com/heydamir/unslop) | CC BY 4.0 | By Damir Sokolovsky (`@heydamir`); retain upstream credit in copies, adaptations, and rendered story videos. |
| `motion-prompt` | [showheyohtaki/motion-prompt](https://github.com/showheyohtaki/motion-prompt) | MIT | By Shohei Ohtaki; see [motion-selection.md](motion-selection.md). |
| `web-perf` & Cloudflare skills | [cloudflare/skills](https://github.com/cloudflare/skills) | Apache-2.0 | Use `web-perf` broadly; load Workers/Wrangler skills only for Cloudflare repositories. |
| `ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | MIT | Core coding and review skill; see [coding.md](coding.md). |
| `superpowers` | [obra/superpowers](https://github.com/obra/superpowers) | MIT | Reviewed at v7.0.1; see CTO compatibility boundaries in [coding.md](coding.md#task-specific-workflow-modules). |
| `protect-offline-python-webapp` | [StochasticResult/protect-offline-python-webapp](https://github.com/StochasticResult/protect-offline-python-webapp) | See upstream repository | Dedicated IP hardening and offline packaging skill for Python backend + JS frontend web apps. |

## Portable installation

Install only the companion skills needed for your host and projects into your personal skills directory (for example `~/.agents/skills` or `~/.codex/skills`):

```sh
# Modern web platform lookup & Core Web Vitals
npx skills add GoogleChrome/modern-web-guidance
npx skills add cloudflare/skills --skill web-perf

# UI & motion suites
npx skills add emilkowalski/skills
```

Standalone repositories can be cloned directly or copied into your personal skills directory alongside `cto-agent-team`:

```sh
git clone https://github.com/DietrichGebert/ponytail.git
git clone https://github.com/heydamir/unslop.git
git clone https://github.com/obra/superpowers.git
git clone https://github.com/StochasticResult/protect-offline-python-webapp.git
```

For dual-host setups sharing one skill directory between Codex and Google Antigravity, register that parent skills folder in `~/.gemini/config/skills.json` under `entries`; see [antigravity-workflow.md](antigravity-workflow.md). Installing `cto-agent-team` does not automatically install or verify any third-party skill.
