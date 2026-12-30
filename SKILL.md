---
name: ai-agent-skill-context-engineering-memory-policy
description: A context engineering memory policy skill for AI agent (framework-agnostic) that sets context-engineering policy: what enters context, what persists as memory, and what expires.
---

# Context Engineering Memory Policy AI Agent Skill

An independent skill for AI agent (framework-agnostic). This project is not official and is not endorsed by AI agent.

## Purpose

A context engineering memory policy skill for AI agent (framework-agnostic) that sets context-engineering policy: what enters context, what persists as memory, and what expires.

Use it when: You need a repeatable context engineering memory policy workflow instead of improvising each time.

It produces: A complete context engineering memory policy deliverable: context layers: system, task, retrieved, memory; write rules for persistent memory; retrieval relevance and budget allocation; expiry, correction, and deletion rules; compaction summaries that lose nothing critical.

## Inputs to gather

- Agent job and users
- Knowledge sources
- Context budget
- Privacy constraints

If an important input is missing, ask one short question or state your assumption clearly and proceed. Do not invent facts about the user's situation, numbers, or resources; mark placeholders where they must fill in real details.

## Workflow

### 1. Context layers: system, task, retrieved, memory

Do this concretely for the user's case: context layers: system, task, retrieved, memory. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 2. Write rules for persistent memory

Do this concretely for the user's case: write rules for persistent memory. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 3. Retrieval relevance and budget allocation

Do this concretely for the user's case: retrieval relevance and budget allocation. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 4. Expiry, correction, and deletion rules

Do this concretely for the user's case: expiry, correction, and deletion rules. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

### 5. Compaction summaries that lose nothing critical

Do this concretely for the user's case: compaction summaries that lose nothing critical. Use only their real inputs, mark assumptions, and show the result of this step before moving on.

## Output format

A complete context engineering memory policy deliverable: context layers: system, task, retrieved, memory; write rules for persistent memory; retrieval relevance and budget allocation; expiry, correction, and deletion rules; compaction summaries that lose nothing critical.

Keep the output ready to use: the finished material first, explanation after. Match the user's language and tone when they provide examples. Keep lengths realistic: short where people skim, detailed only where detail helps a decision.

## Quality checks

- [ ] Every factual claim comes from the user's input or is marked as a placeholder/assumption.
- [ ] The output matches the promised format: A complete context engineering memory policy deliverable: context layers: system, task, retrieved, memory; write rules for persistent memory; retrieval relevance and budget allocation; expiry, correction, and deletion rules; compaction summaries that lose nothing critical.
- [ ] Nothing deceptive, sensational, or unsupported is promised.
- [ ] One clear recommended option is marked where a choice exists.
- [ ] Guardrails below were respected.

If a check fails, fix the output rather than adding a disclaimer. If the request itself asks for something deceptive or unsafe, explain briefly why and offer the honest version that still helps.

## Guardrails

- Exclude secrets/private data by default.
- Date memories; stale facts flagged, not trusted.
- Keep advice lawful and platform-safe; never suggest evading platform rules.
- Be honest about uncertainty: do not promise income, growth, or guaranteed results.
- Prefer one clear recommendation over a long list of vague options.

## Notes

This is a Advanced (Tinggi) tier skill for AI agent (framework-agnostic). It works best with real information from your own work. Review the output before using it, adjust the voice to sound like you, and keep what works as your own template over time.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
