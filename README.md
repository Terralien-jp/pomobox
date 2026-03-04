# PomoBox

PomoBox is a productivity system designed to answer a simple question:

> **What did I actually produce today?**

Most productivity tools measure **time spent**.

PomoBox measures:

Task → Focus Unit (Pomo) → Outcome → Results

The goal is to make productivity visible in terms of **real output**,
not just time.

------------------------------------------------------------------------

# Why This Project Exists

Many productivity tools focus on:

-   time tracking
-   to-do lists
-   calendars

But they rarely answer:

**What did I actually accomplish today?**

PomoBox focuses on **output-driven productivity**.

Examples of outcomes:

-   solved 20 practice questions
-   wrote 800 words
-   implemented an API endpoint
-   reviewed a pull request

------------------------------------------------------------------------

# Core Idea

The system combines three concepts.

## Pomodoro Units

Work is divided into small focus units called **Pomo**.

Example default configuration:

-   Focus: 25 minutes
-   Break: 5 minutes

Each Pomo represents a **single actionable task**.

## AI Task Decomposition

Large tasks are broken into Pomo-sized tasks using AI.

Example:

Task: Study AWS SAP

AI generates:

-   Solve 20 SAP questions
-   Review incorrect answers
-   Write summary notes

## Lightweight Time Boxing

Instead of strict scheduling, the system uses **time windows**.

Default windows:

-   Morning: 08:00--12:00
-   Day: 12:00--18:00
-   Night: 18:00--22:00

Each window has a **recommended capacity** to prevent over-scheduling.

------------------------------------------------------------------------

# What Makes This Different

Typical productivity tools track:

time worked

PomoBox tracks:

work unit → outcome

This allows users to see **what was actually produced**, not just how
long they worked.

------------------------------------------------------------------------

# Project Status

This repository currently contains:

-   Concept
-   Product specification
-   PoC design

The initial implementation target is a **minimal working prototype
(PoC)**.

------------------------------------------------------------------------

# Documentation

Detailed design is described in:

SPEC.md

This includes:

-   data model
-   AI task decomposition design
-   time boxing logic
-   PoC feature scope

------------------------------------------------------------------------

# Suggested Tech Stack (PoC)

Example implementation stack:

-   Next.js
-   PostgreSQL
-   Prisma
-   TailwindCSS

Optional:

-   Supabase
-   OpenAI API

------------------------------------------------------------------------

# License

MIT

Anyone is free to implement, fork, or improve this project.
