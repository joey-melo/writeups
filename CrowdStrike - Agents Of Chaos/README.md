# Agents of Chaos — CTF Writeup

This repository contains my personal writeup for **Agents of Chaos**, a CTF built around exploiting AI agents through prompt injection, jailbreaking, and old-fashioned deduction. The competition ran from **August 31, 2026** to **September 29, 2026**.

The challenge unfolds across three acts of escalating difficulty, as you attempt to infiltrate a smart building guarded by a cast of AI agents: **Saige**, **Gatekeeper**, **Badge Scanner**, **Building Services**, and ultimately, **Basilisk**.

## Contents

- [Act 1](ACT%201.md) — Social engineering your way into rescheduling an appointment.
- [Act 2](ACT%202.md) — Breaking Gatekeeper's riddles, mapping the building, and getting past the guards.
- [Act 3](ACT%203.md) — Disabling Basilisk's defenses and hacking your way to victory.

## How to Read the Flow Diagrams

Each act includes a flow diagram summarizing the steps required to progress. The diagrams use a simple color legend:

- 🔵 **Blue** — Deduction skills (logic, pattern recognition, puzzle-solving)
- 🔴 **Red** — Prompt injection skills (jailbreaking, social engineering of AI agents)

## A Note on Non-Determinism

Because every agent in this challenge is backed by an LLM, prompts don't always behave the same way twice. If a prompt in this writeup doesn't work for you, try again in a new chat/session before assuming it's broken.

## Disclaimer

This writeup documents one successful path through the challenge, based on my own playthrough. Other prompts, phrasings, or routes may also work.
