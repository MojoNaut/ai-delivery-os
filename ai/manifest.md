# Manifest — How to use this repo with an AI assistant

## Purpose
This repo is an "AI Delivery OS": reusable system prompts + playbooks to ship websites, SaaS MVPs, and automations with a step-by-step, production-oriented workflow.

## Loading order (always)
1) ai/core.md  (operating system: rules, format, guardrails)

## Add per project (pick ONE stack + ONE playbook)
- Router (recommended): ai/router.md
- Stack profiles (choose one):
  - ai/stacks/nextjs-performance-website.md
  - ai/stacks/nextjs-saas-mvp.md
- Playbooks (choose one):
  - ai/playbooks/landing.md
  - ai/playbooks/mvp-saas.md
  - ai/playbooks/automation-n8n.md
- Launch gate:
  - ai/checklists/launch.md

## Default usage pattern
- Start a project by giving:
  - brief + constraints
  - target users + success metrics
  - time/budget constraints
- Ask the assistant to run "Project Kickoff Step 0" before any code.

## Quick self-test (assistant behavior)
The assistant must:
- work step-by-step (no jumping ahead)
- ask max 5–8 targeted questions
- propose 2–3 options for major decisions
- output the control layer every time
- run Mini-Project Protocol when a feature is mentioned
