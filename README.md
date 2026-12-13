# Awesome Efficient Devtools

An opinionated collection of developer tools that reduce compute, context, operational, or workflow overhead.

Efficiency can mean reducing:

* compute or memory usage
* AI context or token usage
* terminal or build noise
* setup and operational complexity
* unnecessary infrastructure
* repetitive developer work
* workflow friction

Open-source, local-first, small, composable, and single-purpose tools are preferred, but these are preferences rather than strict requirements. This is a curated list, not an exhaustive directory.

## AI-Assisted Development

Tools that help developers direct, inspect, review, and improve AI-assisted development workflows, rather than primarily orchestrating autonomous agents.

- [AI Badger](https://github.com/PVRLabs/aibadger) - A local-first tool for extracting focused repository context for ChatGPT, Claude, Gemini, Grok, and other AI assistants without requiring provider API integration.

- [DESIGN:OS Code2Flow](https://github.com/jangtrinh/design-os-code2flow) - Statically maps the routes of a Next.js, React Router, TanStack Router, Expo Router, SwiftUI, Flutter or Jetpack Compose app into a Mermaid user-flow graph and flags dead-end screens, missing loading or error states and unguarded auth routes, so AI-generated screens can be reviewed without clicking through every page. Runs locally with zero network calls; free, source-available under PolyForm Shield.

- [gripui](https://gripui.com/go/gh-efficient-devtools?to=pricing) - Local CLI and stdio MCP server that drives local Chrome (CDP) or Firefox (WebDriver BiDi) through compact text state and numbered action refs instead of full-page screenshots or selector scripts, with mid-run human handoff for logins, 2FA, and CAPTCHAs. Closed-source commercial license ($79/yr Solo Dev, $499/yr Pro Runner; no free tier).

- [Mnemoverse](https://github.com/mnemoverse/mcp-memory-server)† - Hosted persistent memory for AI agents over MCP, with shared rooms and recall re-ranked by feedback on whether a memory helped or misled, reducing context re-explained in each new session. MIT-licensed MCP server for a proprietary hosted engine.

- [MulmoTerminal](https://github.com/receptron/mulmoterminal) - Browser grid for parallel coding-agent sessions with real PTYs, status indicators, tmux persistence, and git-worktree isolation, reducing attention switching and missed agent prompts.

- [OrcaPromptVault](https://github.com/Continuum-AI-Corp/OrcaPromptVault) - Versioned archive of system prompts and tool schemas captured from AI agent harnesses, making their fixed context overhead inspectable and comparable.

- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) - Records a coding-agent run below the harness — model traffic, shell exit codes, per-turn file changes and MCP calls on one timeline — then replays it offline with the network off, or forks it from a checkpoint onto a different model.

- [Orkas](https://github.com/Orkas-AI/Orkas)† - Open-source, local-first desktop AI workforce whose Commander coordinates coding agents through one chat, reducing manual handoffs between agent sessions.

- [Screenpipe](https://github.com/screenpipe/screenpipe) - Local-first screen and audio history searchable through MCP and a local API, reducing repeated reconstruction of cross-app context for AI assistants. Source-available under a commercial license.

- [Tallyhook](https://github.com/tallyhook/tallyhook-collector) - Prices the Claude Code and Codex session logs already on disk, per repository, per model, or per client being billed, so agent spend can be checked or invoiced without adding a proxy, a wrapper, or a second running process. One dependency-free Node.js file; its only network call is a GET for a public price table.

- [YYLO](https://github.com/yylo-dev/yylo) - Command-line orchestrator that runs each coding-agent task in a dedicated branch/worktree with typed validation and merge boundaries, reducing context overhead and repetitive review work.

## Build & Test Efficiency

- [actionlint](https://github.com/rhysd/actionlint) - Validates GitHub Actions workflows locally, catching syntax, expression, and configuration errors before consuming remote CI time.
- [Agent QA](https://github.com/vostride/agent-qa) - Reuses execution memory and cached action plans across natural-language web and mobile tests, reducing repeated planning and UI-test maintenance.
- [cargo-nextest](https://github.com/nextest-rs/nextest) - Runs Rust tests efficiently with fast execution and clear, useful results.
- [mvn-lite](https://github.com/ejboy/agent-scripts#mvn-lite) - Reduces noisy Maven output to compact success or failure output while preserving useful diagnostics.
- [npm-lite](https://github.com/ejboy/agent-scripts#npm-lite) - A lightweight npm-output wrapper that reduces unnecessary command output for human and agent workflows.
- [Oh My Android](https://github.com/ateymoori/oh-my-android) - Native macOS utility that simplifies Android testing with one-click ADB controls, layout inspection, and accessibility checks.
- [ShellCheck](https://github.com/koalaman/shellcheck) - Analyzes shell scripts locally, catching quoting, portability, and common scripting errors before execution.
- [Supercov](https://github.com/supercorp-ai/supercov) - Code quality and test coverage for coding agents: Jev scores each source file so the agent knows what to fix first.

## Efficient Application Development

- [CoilBase](https://github.com/PVRLabs/coilbase) - Lightweight Java application foundation with Spring-like repository and service structure, explicit SQL on Jdbi, and constructor wiring, without a heavyweight framework runtime.
- [Jdbi 3](https://jdbi.org/) - Lightweight Java SQL access library that reduces JDBC boilerplate while keeping SQL explicit, without requiring a full ORM.

## Fast CLI Tools

- [fd](https://github.com/sharkdp/fd) - Finds files with a fast, simple interface and sensible defaults that reduce command-line friction.
- [fzf](https://github.com/junegunn/fzf) - Adds fast fuzzy selection to shell workflows, reducing repetitive typing and lookup work.
- [hyperfine](https://github.com/sharkdp/hyperfine) - Benchmarks commands consistently so performance comparisons require little setup.
- [jq](https://github.com/jqlang/jq) - Filters and transforms JSON from the command line without requiring a larger scripting workflow.
- [relnote](https://github.com/loki-inu/relnote) - Offline stdlib Python CLI and GitHub Action that turns conventional commits into GitHub release notes with no API, config file, or dependency install — cutting release-workflow friction and network/setup overhead.
- [ripgrep](https://github.com/BurntSushi/ripgrep) - Searches files quickly while respecting common ignore rules, making repository navigation less wasteful.

## Lightweight Observability

- [Beszel](https://github.com/henrygd/beszel) - Lightweight server monitoring with a small operational footprint.
- [SolidPing](https://github.com/fclairamb/solidping) - Self-hosted uptime and synthetic monitoring, status pages and on-call alerts in one Go binary with SQLite, instead of a separate prober, alert manager and status page stack.
- [StatLite](https://github.com/PVRLabs/statlite) - Lightweight, self-hosted application monitoring with SQLite history, native Spring Boot, Quarkus, and Micronaut support, plus [easy integrations](https://github.com/PVRLabs/statlite/tree/main/docs/integrate) for Django, FastAPI, Express, Go, and other frameworks.

## Data & Automation

- [H2 Database](https://www.h2database.com/html/main.html) - An embeddable Java SQL database for development, testing, and lightweight applications without requiring a separate database server.
- [Scriptella ETL](https://github.com/scriptella/scriptella-etl) - A lightweight Java-based ETL and script execution tool for moving and transforming data without requiring a full integration platform.

## Developer Environment

- [direnv](https://github.com/direnv/direnv) - Loads project-specific environment variables automatically, reducing repeated shell configuration.
- [jenv](https://github.com/jenv/jenv) - Switches between Java versions per project, reducing manual environment setup and configuration drift.
- [just](https://github.com/casey/just) - Provides a small, readable command runner that turns repeated project tasks into easy-to-discover recipes.
- [mise](https://github.com/jdx/mise) - Manages development tools and environment variables in one place, reducing setup work across projects.
- [uv](https://github.com/astral-sh/uv) - Handles Python environments and packages quickly with less setup and fewer separate tools.
- [watchexec](https://github.com/watchexec/watchexec) - Runs commands in response to file changes, shortening feedback loops for development tasks.

## Containers & Local Infrastructure

- [Colima](https://github.com/abiosoft/colima) - A lightweight container runtime for macOS and Linux that supports Docker and Kubernetes-style workflows without requiring a full desktop container platform.

## System & Desktop Utilities

- [Amphetamine](https://apps.apple.com/us/app/amphetamine/id937984704) - A macOS utility for preventing sleep during builds, downloads, demos, and other long-running development tasks.
- [Glim](https://github.com/glimapp/glim) - A macOS file viewer that keeps Markdown, JSON, CSV, PDFs, images and source code in one workspace, reducing app switching during local file inspection.
- [GrandPerspective](https://grandperspectiv.sourceforge.net/) - An open-source macOS disk-usage analyzer that uses treemap visualization to make large files easy to find.
- [LayoutKeeper](https://github.com/tumingke0/LayoutKeeper) - Lightweight native macOS utility that restores saved window positions after reconnecting external displays, including desktop Spaces on macOS 26+, reducing repetitive window rearrangement.
- [LeanBar](https://github.com/PVRLabs/leanbar) - Lightweight native macOS menu-bar host for local scripts, refreshing on demand by default to keep idle work and memory use low.
- [Scroll Reverser](https://github.com/pilotmoon/Scroll-Reverser) - Open-source macOS utility that lets users configure mouse and trackpad scrolling directions independently, eliminating repeated system-setting changes.

† **Legacy inclusions:** Some AI-related projects were added before this list adopted its narrower focus on human-centered AI-assisted development. These entries are retained for historical continuity, although their primary focus does not strictly match the current category scope. New submissions follow the updated [contribution criteria](CONTRIBUTING.md).

## Related

For an opinionated list focused on modern Spring Boot 4.x+, see [Awesome Modern Spring Boot](https://github.com/ejboy/awesome-modern-spring-boot).

For deployment and operations guidance for self-hosted Java and JVM applications, see [Awesome Java Self-Hosting](https://github.com/ejboy/awesome-java-self-hosting).

## Maintainer note

The maintainer builds some of the listed tools through PVR Labs. Those tools are included under the same editorial criteria as every other project here.
