# model-router

[![License: MIT](https://img.shields.io/github/license/Zavelinski/model-router)](LICENSE)
[![Stars](https://img.shields.io/github/stars/Zavelinski/model-router?style=flat)](https://github.com/Zavelinski/model-router/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/Zavelinski/model-router)](https://github.com/Zavelinski/model-router/commits)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-8A2BE2)](https://claude.com/claude-code)

Cost-aware model routing for Claude Code. Route cheap subtasks (search, boilerplate, docs, renames) to Sonnet/Haiku and reserve Opus for design, hard debugging, and final verification, instead of paying top-tier price for mechanical work.

## Why

A community datapoint: a Sonnet sub-agent for low-complexity work cut cost ~50% vs running everything on the top model, the win existed but was hidden behind manual wiring. And orchestration (not retraining) is what closes gaps: AI21 Maestro reaches top-tier SWE-bench Verified purely by allocating compute well ([ai21.com](https://www.ai21.com/blog/test-time-compute-swe-bench/)). Routing is the cheap-side analogue.

## What you get

`/model-router` (skill): a routing policy (which subtasks go cheap vs expensive), how to apply it via Workflow per-stage `model`, subagent delegation, or `/model` switches, plus a verification recipe so you prove the saving instead of assuming it.

Skill-only by design: no always-on session overlay, so it adds zero per-session token cost.

## Install

### Option 1 — claude-code-skills marketplace (recommended)

```bash
/plugin marketplace add Zavelinski/claude-code-skills
/plugin install model-router@claude-code-skills
```

Update later with `/plugin marketplace update claude-code-skills`.

### Option 2 — standalone marketplace

```bash
/plugin marketplace add Zavelinski/model-router
/plugin install model-router@model-router
```

## Usage

Run `/model-router` (or "route this") when planning mixed-difficulty work. State a one-line override policy to customize for the session.

## Limits

A skill cannot silently change the main session model; routing is applied through Workflow per-stage model, subagent delegation, or an explicit `/model` switch. The ~50% figure is one workload, measure your own delta.

## License

MIT

---

Part of the **[claude-code-skills](https://github.com/Zavelinski/claude-code-skills)** collection: a suite of focused, original Claude Code skills.
