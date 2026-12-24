# Rixmerz Claude Code marketplace

Owner-namespace marketplace for the Rixmerz Claude Code plugins. This repo only
*indexes* the plugins — each one lives in and is installed from its own
repository.

## Install

```sh
claude plugin marketplace add Rixmerz/claude-plugins
claude plugin install flowtrace@rixmerz
claude plugin install livespec@rixmerz
claude plugin install vise@rixmerz
claude plugin install android-layout-inspector@rixmerz
claude plugin install angular-mcp@rixmerz
```

Restart Claude Code afterwards.

## Update

```sh
claude plugin marketplace update rixmerz   # re-read this index
claude plugin update livespec              # or any other plugin name below
```

A plugin update requires restarting Claude Code to take effect.

## Plugins

| Plugin | Source | What it does |
|---|---|---|
| `flowtrace` | [Rixmerz/flowtrace-debugger](https://github.com/Rixmerz/flowtrace-debugger) (`plugin/`) | Runtime tracing for Java, Python, Node and TypeScript; analyzes `flowtrace.jsonl` |
| `livespec` | [Rixmerz/livespec](https://github.com/Rixmerz/livespec) (`plugin/`) | Code intelligence + Spec traceability: MCP server, subagent, Skill |
| `mini-vise` | [Rixmerz/mini-vise](https://github.com/Rixmerz/mini-vise) (`plugin/`) | Spec-first pipeline: dev, qa, review subagents walk your proposal |
| `vise` | [Rixmerz/vise](https://github.com/Rixmerz/vise) | Phase-gated workflows, cross-project experience memory, git snapshots |
| `eyes` | [Rixmerz/eyes-mcp](https://github.com/Rixmerz/eyes-mcp) | Visual eyes for agents on Hyprland/Wayland: capture monitors, windows or regions inline as PNG |
| `dwg-engine` | [Rixmerz/dwg-engine](https://github.com/Rixmerz/dwg-engine) | Generate real DWG files with no paid CAD — ezdxf + ODA File Converter in Docker |
| `layout-inspector` | [Rixmerz/layout-inspector](https://github.com/Rixmerz/layout-inspector) | Measures **web page** layout in a headless browser: overlaps, clipping, truncation, z-index |
| `android-layout-inspector` | [Rixmerz/android-layout-inspector-mcp](https://github.com/Rixmerz/android-layout-inspector-mcp) | Measures a **live Android UI** over adb: overlaps, clipping, sub-48dp touch targets, occluded and unlabeled controls |
| `rastro` | [Rixmerz/rastro](https://github.com/Rixmerz/rastro) | Browser for AI agents: minimal interactive view (~60 tokens a page), causal action-to-effect trace, investigation on demand |
| `muscle-memory` | [Rixmerz/muscle-memory](https://github.com/Rixmerz/muscle-memory) (`plugin/`) | Records tool calls where you opted in, mines the sequences that repeat, and compiles the ones that clear the gates into hooks you approved |
| `angular-mcp` | [Rixmerz/angular-mcp](https://github.com/Rixmerz/angular-mcp) | The semantic graph of an **Angular** project as query tools: components, DI, signals, routes, HTTP calls, impact analysis and architecture rules |
| `tasky` | [Rixmerz/tasky](https://github.com/Rixmerz/tasky) | Visual task ledger fed by hooks at zero token cost: prompts, subagents and results, chat queue, headless workers and a local dashboard |
| `hide` | [Rixmerz/hide](https://github.com/Rixmerz/hide) | Keeps secrets out of the model's context: API keys in prompts are blocked, named in a side terminal, stored in the OS keychain and used by name through `hide exec` |
| `locks` | [Rixmerz/locks](https://github.com/Rixmerz/locks) | One core that routes each task to a model × effort cell, runs it as a one-shot worker, escalates on evidence, and remembers what failed across repositories; livespec built in, local board UI |
| `tanka` | [Rixmerz/tanka](https://github.com/Rixmerz/tanka) (`plugin/`) | Harness that turns Haiku into a personal assistant you can delegate to: per-class MCP tool policy, confirm-before-send, loop guard, objectives with done-criteria |
| `tanka-link` | [Rixmerz/tanka](https://github.com/Rixmerz/tanka) (`link/`) | Registers every Claude Code session with your local Tanka so it can send a prompt into one |
| `fresh-dev` | [Rixmerz/fresh-dev](https://github.com/Rixmerz/fresh-dev) | Deno Fresh specialist: semantic MCP over routes, islands and server/client boundaries, Fresh skills, structural validator, hooks and deno lsp wiring |
| `hono-dev` | [Rixmerz/hono-dev](https://github.com/Rixmerz/hono-dev) | Hono 4.x specialist: semantic MCP over routes with full mounted paths, middleware and validators, 36 lint rules with a CI CLI, Hono skills and hooks |
| `gmail-reader` | [Rixmerz/gmail-reader-mcp](https://github.com/Rixmerz/gmail-reader-mcp) | **Read-only Gmail**: sign in once by hand, then list, search and read whole conversations with their attachments headless; nothing can be sent or deleted, and marking as read is an option you turn on |
| `project-foresight` | [Rixmerz/project-foresight](https://github.com/Rixmerz/project-foresight) | Skill that finds what a project will need before someone runs into it: latent needs, missing capabilities and risks, with techniques drawn from needs that surfaced late in real long-running projects |
| `flash` | [Rixmerz/flash](https://github.com/Rixmerz/flash) | Fast **Rust** development: build setup, Rust skills, independent review, auto-format and check-at-stop hooks, installable rules |
| `criticalthinking` | [Rixmerz/Critical-thinking](https://github.com/Rixmerz/Critical-thinking) (`plugin/`) | Plans and audits web pages so a stranger understands them, detects clichés and AI slop, and adds two subagents that review finished work blind |

## Why a separate repo

`rixmerz` is an owner namespace, not a plugin. Declaring it inside a plugin's
own repository means any *other* repo that also declares a marketplace named
`rixmerz` silently displaces it — Claude Code keys marketplaces by name, so the
last one registered wins and every plugin from the previous one stops
resolving. Keeping the index in its own repo makes the namespace
unambiguous: one manifest owns the name, and plugin repos only ship
`plugin.json`.
