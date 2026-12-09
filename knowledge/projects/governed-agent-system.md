---
title: Governed multi-agent system (independent)
source: https://rishi-portfolio-orcin.vercel.app/#work
---

# Governed multi-agent system

## What it is

An independent, ongoing project: a personal AI operating system that Rishi runs every day, built on Claude Code with Model Context Protocol (MCP) tool servers. Several agents handle different kinds of work, and the system, not the agents, decides what each one is allowed to do.

## How it is governed

- Approval gates: any outward or irreversible action (sending, publishing, deploying, spending) waits for Rishi's explicit approval. Agents draft; he decides.
- Audit trail: every agent step writes an action line (time, agent, action, target, outcome) to a run log.
- Scoped permissions: each agent can write only to the places its role needs.
- Kill switches: each agent or automation can be paused from one setting.
- No self-editing: agents cannot change their own guardrails or permissions. If a rule blocks a task, the agent stops and reports instead of loosening the rule.

## Why it matters for his work

It is the same pattern a business needs before it lets agents touch customers or money: useful automation with human approval, an audit trail and a way to stop it. The details of what it runs are private; the governance design is what he can walk through in an interview.
