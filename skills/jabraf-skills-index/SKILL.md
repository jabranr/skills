---
name: jabraf-skills-index
description: Index of Jabran's whole skill library. It finds the right skill for a task and loads it even when that skill is not installed here. Load at the start of any software task (planning, specs, TDD, debugging, review, commits and PRs, CI, security, performance, docs, frontend design, animation, Remotion video, SEO, `@jabraf/*` setup), or when a skill names another skill that this environment lacks.
---

# `jabraf-skills-index`

This one skill covers the whole library, so an environment only needs it
installed. It lists every skill, says when to use each one, and gives a
`target` URL to load it from.

## Steps

1. **Pick.** Match the task to the catalog below. When two skills look like a
   fit, check **Overlaps**. A task can need several skills, one per concern
   (for example spec, then plan, then TDD). Done when each concern in the task
   has a skill, or you have checked the catalog and nothing fits (then go on
   without a skill).
2. **Load** each picked skill, using the first route that works:
   1. The skill is already available in this environment (it is in your skill
      list, under its own name or, for a skill tagged with a plugin, as
      `<plugin>:<name>`): invoke it the normal way.
   2. Run `npx -y skills@1.5.12 use <target>` with the skill's target. The
      output is the skill's `SKILL.md`, followed by a temporary directory that
      holds its supporting files. Follow that output as if the skill had been
      invoked, and read any relative path it mentions from that directory. Load
      each skill once per session.
   3. If `npx` or git is not available, fetch
      `https://raw.githubusercontent.com/<owner>/<repo>/<branch>/<path>/SKILL.md`
      (the same parts as the target URL) and fetch each relative file it
      mentions from the same base.

   Done when the skill's instructions are in context. If no route works, tell
   the user which skill could not be loaded and why.

3. **Chain.** When a loaded skill tells you to use another skill (for example
   `jabraf-dev-setup` uses the granular `jabraf-*` skills), find that skill in
   this index and load it the same way.

The targets are the library the user chose. Whatever a route loads from them
counts as an installed skill.

## Overlaps

- **Tests:** `test-driven-development` is the default for any logic change or
  bug fix. Use `tdd` when the user asks for test-first work, red-green-refactor
  or integration tests by name.
- **Review:** `code-review-and-quality` reviews one diff or PR.
  `code-review` reviews everything since a fixed point against the repo's
  standards and the spec it came from.
- **Shaping:** `idea-refine` is for a vague idea that needs options.
  `interview-me` finds the user's real intent when the ask is underspecified.
  `grilling` stress-tests a plan the user already has, and `grill-with-docs`
  does the same while recording ADRs and a glossary.
- **Bugs:** `debugging-and-error-recovery` is the default when something
  breaks. Use `diagnosing-bugs` for a hard bug or performance regression that
  has resisted a first pass.
- **Spec to code:** `spec-driven-development` writes a spec. `to-spec` turns
  the conversation into a spec on the issue tracker. `implement-spec` builds
  from what `to-spec` produced, and `implement` builds from any spec or
  tickets. Whichever builds, `incremental-implementation` sets the size of each
  slice.
- **Browser:** `playwright-cli` is the default for driving a page (open,
  click, fill, snapshot). Use `browser-testing-with-devtools` for DevTools
  work such as network, console and performance profiling. Prefer both over
  a Playwright MCP server, and prefer `gh` over a GitHub MCP server.
- **Architecture:** `codebase-design` designs a single module.
  `improve-codebase-architecture` scans the whole codebase for improvements.
- **UI:** `hallmark` is for new sites and pages. `frontend-ui-engineering` is
  for components and app UI in existing code. `stageshow` is for faux product
  UI and demo animations. `frontend-design` is general visual-design guidance
  for any UI, and `unslop` reworks UI that already looks generic.
- **Remotion:** start with `remotion-best-practices`. When it points to a
  sibling such as `./remotion-create/`, load that skill from this index.
- **Motion:** `animate` builds an animation. `review-animations` critiques
  existing motion code. `improve-animations` audits the whole codebase.
- **SEO:** in a repo with `seo.config.yaml`, the `jabraf-seo-*` skills run
  Jabran's SEO loop (issues, PRs, schedules), and `jabraf-seo-audit` is its
  weekly audit. The `searchfit-seo` skills, `seo-audit` among them, are
  one-off audits and optimisations for any site.
- **CI:** `ci-cd-and-automation` covers pipelines in general. The
  `jabraf-workflows-*` skills wire up `jabranr/workflows`, so use them first in
  Jabran's repos.
- **Pre-commit hooks:** use `jabraf-lint-staged` in projects on `@jabraf/dev`,
  and `setup-pre-commit` everywhere else.
- **Baseline:** `jabraf-ground-rules` applies to every task in Jabran's repos.
  Load it together with the task's own skill.

## Catalog

Format: `name`: when to use it. `target`

<!-- catalog:start -->
<!-- Generated by `npm run skills:index` from scripts/skills-index/catalog.json. Edit that file, not this block. -->

### Shape, specify and plan

- `idea-refine`: a raw or vague idea needs options generated, then narrowed to one concept. `https://github.com/addyosmani/agent-skills/tree/main/skills/idea-refine`
- `interview-me`: the ask is underspecified and the user's real intent is unknown. `https://github.com/addyosmani/agent-skills/tree/main/skills/interview-me`
- `grilling` (plugin `mattpocock-skills`): the user wants an existing plan, decision or idea stress-tested. `https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling`
- `grill-with-docs` (plugin `mattpocock-skills`): stress-test a plan and record ADRs and a glossary while doing it. `https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs`
- `domain-modeling` (plugin `mattpocock-skills`): build or sharpen a project's domain model and ubiquitous language. `https://github.com/mattpocock/skills/tree/main/skills/engineering/domain-modeling`
- `spec-driven-development`: a project, feature or significant change has no spec or PRD yet. `https://github.com/addyosmani/agent-skills/tree/main/skills/spec-driven-development`
- `to-spec` (plugin `mattpocock-skills`): turn the current conversation into a spec published to the issue tracker. `https://github.com/mattpocock/skills/tree/main/skills/engineering/to-spec`
- `to-tickets` (plugin `mattpocock-skills`): break a plan, spec or conversation into tracer-bullet tickets with blocking edges on the issue tracker. `https://github.com/mattpocock/skills/tree/main/skills/engineering/to-tickets`
- `wayfinder` (plugin `mattpocock-skills`): plan work too big for one session as a map of decision tickets on the issue tracker. `https://github.com/mattpocock/skills/tree/main/skills/engineering/wayfinder`
- `to-questionnaire` (plugin `mattpocock-skills`): turn an open decision into a questionnaire for someone else to fill in. `https://github.com/mattpocock/skills/tree/main/skills/productivity/to-questionnaire`
- `planning-and-task-breakdown`: a spec or clear requirements exist and need ordered, sized tasks. `https://github.com/addyosmani/agent-skills/tree/main/skills/planning-and-task-breakdown`
- `prototype` (plugin `mattpocock-skills`): a throwaway prototype answers a state-model or UI design question. `https://github.com/mattpocock/skills/tree/main/skills/engineering/prototype`
- `research` (plugin `mattpocock-skills`): investigate a question against primary sources and save findings as Markdown in the repo. `https://github.com/mattpocock/skills/tree/main/skills/engineering/research`
- `source-driven-development`: framework or library choices must be verified against official docs, with citations. `https://github.com/addyosmani/agent-skills/tree/main/skills/source-driven-development`

### Build

- `implement` (plugin `mattpocock-skills`): implement a piece of work from a spec or set of tickets. `https://github.com/mattpocock/skills/tree/main/skills/engineering/implement`
- `implement-spec` (plugin `mattpocock-skills`): implement the output of `to-spec` and its tickets. `https://github.com/mattpocock/skills/tree/main/skills/engineering/implement-spec`
- `incremental-implementation`: a change touches more than one file, rolls out behind a flag, or feels too big for one step. `https://github.com/addyosmani/agent-skills/tree/main/skills/incremental-implementation`
- `test-driven-development`: any logic change, bug fix or behaviour change: red-green-refactor by default. `https://github.com/addyosmani/agent-skills/tree/main/skills/test-driven-development`
- `tdd` (plugin `mattpocock-skills`): the user explicitly asks for test-first, red-green-refactor, or integration tests. `https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd`
- `api-and-interface-design`: designing a REST/GraphQL endpoint, type contract, module boundary or other public interface. `https://github.com/addyosmani/agent-skills/tree/main/skills/api-and-interface-design`
- `codebase-design` (plugin `mattpocock-skills`): designing or deepening one module's interface, placing a seam, making code testable. `https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design`
- `improve-codebase-architecture` (plugin `mattpocock-skills`): scan a whole codebase for deepening opportunities and report them visually. `https://github.com/mattpocock/skills/tree/main/skills/engineering/improve-codebase-architecture`
- `code-simplification`: working code needs to be clearer without changing behaviour. `https://github.com/addyosmani/agent-skills/tree/main/skills/code-simplification`
- `deprecation-and-migration`: removing or replacing a system, API or feature, or a zero-downtime schema migration. `https://github.com/addyosmani/agent-skills/tree/main/skills/deprecation-and-migration`
- `constraint-driven-development`: set or enforce a written quality bar (CONSTRAINTS.md); agents are skipping tests or silencing checks. `https://github.com/addyosmani/agent-skills/tree/main/skills/constraint-driven-development`
- `doubt-driven-development`: high-stakes or unfamiliar work where each decision gets an adversarial fresh-context review. `https://github.com/addyosmani/agent-skills/tree/main/skills/doubt-driven-development`

### Debug, verify and harden

- `debugging-and-error-recovery`: a test fails, a build breaks, or behaviour does not match expectations. `https://github.com/addyosmani/agent-skills/tree/main/skills/debugging-and-error-recovery`
- `diagnosing-bugs` (plugin `mattpocock-skills`): a hard bug or performance regression that needs a disciplined diagnosis loop. `https://github.com/mattpocock/skills/tree/main/skills/engineering/diagnosing-bugs`
- `browser-testing-with-devtools`: inspect DOM, console, network or performance in a real browser via Chrome DevTools MCP. `https://github.com/addyosmani/agent-skills/tree/main/skills/browser-testing-with-devtools`
- `playwright-cli`: drive a real browser from the shell: open, click, fill, snapshot or screenshot a page; use instead of a Playwright MCP server. `https://github.com/microsoft/playwright-cli/tree/main/skills/playwright-cli`
- `performance-optimization`: performance requirements, suspected regressions, Core Web Vitals, N+1 queries, profiling. `https://github.com/addyosmani/agent-skills/tree/main/skills/performance-optimization`
- `observability-and-instrumentation`: adding logging, metrics, tracing or alerting, or production issues are undiagnosable. `https://github.com/addyosmani/agent-skills/tree/main/skills/observability-and-instrumentation`
- `security-and-hardening`: untrusted input, auth, sessions, secrets, third-party integrations, dependency audits, privacy. `https://github.com/addyosmani/agent-skills/tree/main/skills/security-and-hardening`

### Review

- `code-review-and-quality`: review one diff or pull request before it merges. `https://github.com/addyosmani/agent-skills/tree/main/skills/code-review-and-quality`
- `code-review` (plugin `mattpocock-skills`): review everything since a fixed point (branch, tag, merge-base) against repo standards and the originating spec. `https://github.com/mattpocock/skills/tree/main/skills/engineering/code-review`

### Git, PRs and issues

- `git-workflow-and-versioning`: branching, splitting a messy tree into atomic commits, conflicts, releases, semver, changelogs. `https://github.com/addyosmani/agent-skills/tree/main/skills/git-workflow-and-versioning`
- `caveman-commit`: write a terse Conventional Commits message. `https://github.com/JuliusBrussee/caveman/tree/main/skills/caveman-commit`
- `pr` (plugin `mattpocock-skills`): write a pull request body. `https://github.com/mattpocock/skills/tree/main/skills/engineering/pr`
- `gh`: drive the GitHub CLI: structured output, pagination, search, `gh api`. `https://github.com/cli/cli/tree/trunk/skills/gh`
- `triage` (plugin `mattpocock-skills`): move issues and external PRs through triage: categorise, verify, label. `https://github.com/mattpocock/skills/tree/main/skills/engineering/triage`
- `setup-matt-pocock-skills` (plugin `mattpocock-skills`): configure a repo's issue tracker, triage labels and domain-doc layout for the Matt Pocock engineering skills. `https://github.com/mattpocock/skills/tree/main/skills/engineering/setup-matt-pocock-skills`
- `setup-pre-commit` (plugin `mattpocock-skills`): Husky pre-commit with lint-staged, typecheck and tests, outside the `@jabraf/dev` stack. `https://github.com/mattpocock/skills/tree/main/skills/misc/setup-pre-commit`

### CI and shipping

- `ci-cd-and-automation`: set up or change build, test and deploy pipelines in general. `https://github.com/addyosmani/agent-skills/tree/main/skills/ci-cd-and-automation`
- `jabraf-workflows-pr-checks`: add PR checks (test, lint, format, typecheck) via `jabranr/workflows`. `https://github.com/jabranr/skills/tree/main/skills/jabraf-workflows-pr-checks`
- `jabraf-workflows-npm-publish`: publish to npm on merge to main via `jabranr/workflows`. `https://github.com/jabranr/skills/tree/main/skills/jabraf-workflows-npm-publish`
- `jabraf-workflows-integration`: run Playwright e2e, smoke, functional or visual tests on PRs via `jabranr/workflows`. `https://github.com/jabranr/skills/tree/main/skills/jabraf-workflows-integration`
- `jabraf-workflows-performance-audit`: add a Lighthouse audit step to an existing workflow. `https://github.com/jabranr/skills/tree/main/skills/jabraf-workflows-performance-audit`
- `jabraf-workflows-wait-cf-pages`: add a step that waits for a Cloudflare Pages deployment to finish. `https://github.com/jabranr/skills/tree/main/skills/jabraf-workflows-wait-cf-pages`
- `secureci`: create, edit, validate, run locally or pin/lock GitHub Actions workflows with `@secureci/cli`; use instead of actionlint. `https://github.com/secure-ci/cli/tree/main/skills/secureci`
- `shipping-and-launch`: pre-launch checklist, monitoring, staged rollout or rollback plan for production. `https://github.com/addyosmani/agent-skills/tree/main/skills/shipping-and-launch`

### Docs, agent context and session

- `documentation-and-adrs`: record an architecture decision (ADR) or document a public API or shipped feature. `https://github.com/addyosmani/agent-skills/tree/main/skills/documentation-and-adrs`
- `writing-for-agents` (plugin `mattpocock-skills`): create or edit a skill, AGENTS.md or CLAUDE.md. `https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-for-agents`
- `context-engineering`: set up rules files and context for a project, or output quality is degrading. `https://github.com/addyosmani/agent-skills/tree/main/skills/context-engineering`
- `using-agent-skills`: general method for deciding which skill or workflow applies to a piece of work. `https://github.com/addyosmani/agent-skills/tree/main/skills/using-agent-skills`
- `handoff` (plugin `mattpocock-skills`): compact the conversation into a handoff document for another agent. `https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff`
- `retro` (plugin `mattpocock-skills`): run a retrospective on a coding session. `https://github.com/mattpocock/skills/tree/main/skills/engineering/retro`
- `caveman`: the user asks for caveman mode, brevity or fewer tokens. `https://github.com/JuliusBrussee/caveman/tree/main/skills/caveman`
- `humanizer` (plugin `humanizer`): strip AI tells from prose; run on every reply after the concise-response rule. `https://github.com/blader/humanizer/tree/main`
- `git-guardrails-claude-code` (plugin `mattpocock-skills`): add Claude Code hooks that block dangerous git commands. `https://github.com/mattpocock/skills/tree/main/skills/misc/git-guardrails-claude-code`
- `wizard` (plugin `mattpocock-skills`): generate an interactive bash wizard for steps only a human can do. `https://github.com/mattpocock/skills/tree/main/skills/engineering/wizard`
- `teach` (plugin `mattpocock-skills`): teach the user a new skill or concept inside this workspace. `https://github.com/mattpocock/skills/tree/main/skills/productivity/teach`
- `wait-what` (plugin `mattpocock-skills`): the user did not follow the last message: re-pitch it plainly. `https://github.com/mattpocock/skills/tree/main/skills/productivity/wait-what`

### Frontend, design and motion

- `frontend-ui-engineering`: build or change components, layouts and app UI; accessibility; state. `https://github.com/addyosmani/agent-skills/tree/main/skills/frontend-ui-engineering`
- `ui-sdk`: build UI with ui-sdk (React, Vue, Svelte, Solid, web components), or a component it lacks from @ui-sdk/core; only when the project has @ui-sdk/* or the user names ui-sdk. `https://github.com/vercel-labs/ui/tree/main/packages/core/skills/ui-sdk`
- `hallmark`: build or design a new site or page that should look designed; an existing design only when the user names Hallmark. `https://github.com/nutlope/hallmark/tree/main/skills/hallmark`
- `frontend-design` (plugin `frontend-design`): distinctive, intentional visual design for new UI or a reshaped one. `https://github.com/anthropics/claude-plugins-official/tree/main/plugins/frontend-design/skills/frontend-design`
- `unslop` (plugin `unslop`): turn generic, AI-looking UI into a designed interface with its own character. `https://github.com/heydamir/unslop/tree/main/skills/unslop`
- `stageshow`: faux product UI: mock app windows, dashboards, cursor walkthrough or demo animations. `https://github.com/benjitaylor/skills/tree/main/stageshow`
- `pick-ui-library`: choose a library for a frontend task from a curated list. `https://github.com/emilkowalski/skills/tree/main/skills/pick-ui-library`
- `animate`: build a new animation or transition. `https://github.com/emilkowalski/skills/tree/main/skills/animate`
- `review-animations`: critique existing animation or motion code. `https://github.com/emilkowalski/skills/tree/main/skills/review-animations`
- `improve-animations`: audit a whole codebase's motion and write prioritised improvement plans. `https://github.com/emilkowalski/skills/tree/main/skills/improve-animations`

### `@jabraf` tooling

- `jabraf-ground-rules`: every coding, repo, review, commit, PR or CI task in Jabran's projects: load alongside the task's skill. `https://github.com/jabranr/skills/tree/main/skills/jabraf-ground-rules`
- `jabraf-dev-setup`: full `@jabraf/dev` stack or greenfield setup; chains the granular skills below. `https://github.com/jabranr/skills/tree/main/skills/jabraf-dev-setup`
- `jabraf-tsconfig`: add or configure `tsconfig.json` from a `@jabraf/dev` preset. `https://github.com/jabranr/skills/tree/main/skills/jabraf-tsconfig`
- `jabraf-prettier`: add Prettier with the `@jabraf/dev` base, or fix/migrate legacy `@jabraf/prettier`. `https://github.com/jabranr/skills/tree/main/skills/jabraf-prettier`
- `jabraf-eslint`: add ESLint with the `@jabraf/dev` base. `https://github.com/jabranr/skills/tree/main/skills/jabraf-eslint`
- `jabraf-oxlint`: add oxlint with the `@jabraf/dev` base, alone or beside ESLint. `https://github.com/jabranr/skills/tree/main/skills/jabraf-oxlint`
- `jabraf-vitest`: add Vitest with `@jabraf/dev`'s `baseVitestConfig`. `https://github.com/jabranr/skills/tree/main/skills/jabraf-vitest`
- `jabraf-playwright`: add Playwright with `@jabraf/dev`'s `basePlaywrightConfig`. `https://github.com/jabranr/skills/tree/main/skills/jabraf-playwright`
- `jabraf-commitlint`: add commitlint with the `@jabraf/dev` conventional-commits base. `https://github.com/jabranr/skills/tree/main/skills/jabraf-commitlint`
- `jabraf-lint-staged`: add lint-staged and a Husky pre-commit hook with `@jabraf/dev`. `https://github.com/jabranr/skills/tree/main/skills/jabraf-lint-staged`
- `jabraf-app-config-setup`: set up `@jabraf/app-config`, feature flags, or `jabraf-config build`. `https://github.com/jabranr/skills/tree/main/skills/jabraf-app-config-setup`

### Video (Remotion)

- `remotion-best-practices` (plugin `remotion`): start here for any Remotion work: routes to the skills below. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-best-practices`
- `remotion-create` (plugin `remotion`): create a new Remotion video or project. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-create`
- `remotion-markup` (plugin `remotion`): write Remotion React markup: content, animation, effects. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-markup`
- `remotion-interactivity` (plugin `remotion`): make layers, timing and styles editable in Remotion Studio. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-interactivity`
- `remotion-captions` (plugin `remotion`): transcribe, display and animate captions. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-captions`
- `remotion-maps` (plugin `remotion`): map animations. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-maps`
- `remotion-multimedia` (plugin `remotion`): audio and video media through Mediabunny. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-multimedia`
- `remotion-studio` (plugin `remotion`): preview a video in Remotion Studio. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-studio`
- `remotion-render` (plugin `remotion`): export a video, still or OpenTimelineIO timeline. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-render`
- `remotion-saas` (plugin `remotion`): build an app around Remotion. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-saas`
- `remotion-docs` (plugin `remotion`): search Remotion documentation. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-docs`
- `remotion-upgrade` (plugin `remotion`): upgrade Remotion and related packages. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-upgrade`
- `remotion-license` (plugin `remotion`): Remotion licensing, terms and FAQs. `https://github.com/remotion-dev/claude-code-plugin/tree/main/skills/remotion-license`

### SEO loop

- `jabraf-seo-setup`: onboard a repo to Jabran's SEO loop, migrate it off old kit copies, or create its SEO scheduled tasks. `https://github.com/jabranr/skills/tree/main/skills/jabraf-seo-setup`
- `jabraf-seo-research`: weekly SEO loop research: Search Console and OpenSEO opportunities into `seo:brief` issues. `https://github.com/jabranr/skills/tree/main/skills/jabraf-seo-research`
- `jabraf-seo-brief`: turn one SEO loop opportunity (query or URL) into a writer brief; used by research and audit. `https://github.com/jabranr/skills/tree/main/skills/jabraf-seo-brief`
- `jabraf-seo-writer`: write or rewrite one page from an `seo:*` issue and open a draft PR. `https://github.com/jabranr/skills/tree/main/skills/jabraf-seo-writer`
- `jabraf-seo-qa`: QA SEO loop draft PRs, then merge, promote and publish when the merge gates hold; holds seo-lint. `https://github.com/jabranr/skills/tree/main/skills/jabraf-seo-qa`
- `jabraf-seo-publish`: after an SEO loop PR is merged and deployed: verify live, submit for indexing, close the issue. `https://github.com/jabranr/skills/tree/main/skills/jabraf-seo-publish`
- `jabraf-seo-audit`: weekly SEO loop audit of existing pages into `seo:refresh` and `seo:technical` issues. `https://github.com/jabranr/skills/tree/main/skills/jabraf-seo-audit`
- `jabraf-seo-conversion`: monthly SEO loop conversion analysis that updates research weights in `seo.config.yaml`. `https://github.com/jabranr/skills/tree/main/skills/jabraf-seo-conversion`

### SEO and content

- `seo-audit` (plugin `searchfit-seo`): full SEO audit of a site or codebase. `https://github.com/searchfit/searchfit-seo/tree/main/skills/seo-audit`
- `technical-seo` (plugin `searchfit-seo`): technical SEO: crawlability, indexing, speed, structured site issues. `https://github.com/searchfit/searchfit-seo/tree/main/skills/technical-seo`
- `on-page-seo` (plugin `searchfit-seo`): optimise one page: title, meta, headings, content. `https://github.com/searchfit/searchfit-seo/tree/main/skills/on-page-seo`
- `schema-markup` (plugin `searchfit-seo`): generate JSON-LD structured data for a page. `https://github.com/searchfit/searchfit-seo/tree/main/skills/schema-markup`
- `broken-links` (plugin `searchfit-seo`): find and fix broken links. `https://github.com/searchfit/searchfit-seo/tree/main/skills/broken-links`
- `internal-linking` (plugin `searchfit-seo`): analyse and improve internal linking. `https://github.com/searchfit/searchfit-seo/tree/main/skills/internal-linking`
- `keyword-clustering` (plugin `searchfit-seo`): cluster keywords into topics mapped to pages. `https://github.com/searchfit/searchfit-seo/tree/main/skills/keyword-clustering`
- `content-strategy` (plugin `searchfit-seo`): plan an SEO content strategy. `https://github.com/searchfit/searchfit-seo/tree/main/skills/content-strategy`
- `content-brief` (plugin `searchfit-seo`): write a brief for one article or page. `https://github.com/searchfit/searchfit-seo/tree/main/skills/content-brief`
- `content-translation` (plugin `searchfit-seo`): translate and localise content for international SEO. `https://github.com/searchfit/searchfit-seo/tree/main/skills/content-translation`
- `ai-visibility` (plugin `searchfit-seo`): how a brand shows up in ChatGPT, Claude, Gemini and Perplexity answers. `https://github.com/searchfit/searchfit-seo/tree/main/skills/ai-visibility`

### Plugin parts only Claude Code can load

These plugins also ship agents, commands, hooks or MCP servers. Their skills are listed above; for the rest, install the plugin in Claude Code with `/plugin install <plugin> --marketplace jabranr/skills`.

- `searchfit-seo`: `agents`, `commands`
- `humanizer`: `agents`

<!-- catalog:end -->
