# PomoBox

AI-assisted Pomodoro task system with lightweight time boxing and
outcome tracking.

This project aims to combine: - Pomodoro-style focus sessions - AI task
decomposition - Lightweight time boxing - Outcome tracking

The goal is **not just time tracking but outcome tracking**.

This repository contains the **product specification for a PoC
implementation**.

Anyone is free to implement it.

License: MIT

------------------------------------------------------------------------

# Concept

Most productivity tools measure **time spent**.

This tool focuses on:

Task → Pomo → Outcome → Results

The goal is to measure **what was actually produced**.

------------------------------------------------------------------------

# Core Ideas

## 1. Pomodoro Unit (Pomo)

A Pomo is the base unit of work.

Default structure:

-   Focus: 25 minutes
-   Break: 5 minutes
-   Cycle: 30 minutes

However: - Focus duration is configurable - Break duration is
configurable - Break sessions are optional

Statistics track **focus sessions**, not break sessions.

------------------------------------------------------------------------

## 2. AI Task Decomposition

Users input a **large task**.

Example:

Study AWS SAP

The AI decomposes it into Pomo-sized tasks.

Example output:

1.  Solve 20 SAP practice questions
2.  Review incorrect answers
3.  Write notes for key patterns

Each item should be: - actionable - completable within one Pomo

------------------------------------------------------------------------

## 3. Time Boxing (Lightweight)

Instead of strict calendar scheduling, the system uses **daily time
windows**.

Default windows:

Morning: 08:00--12:00\
Day: 12:00--18:00\
Night: 18:00--22:00

Users can customize: - start time - end time - enabled / disabled

------------------------------------------------------------------------

## 4. Capacity Planning

Each time window has a **recommended Pomo capacity**.

Recommendation is based on **75% utilization**.

Formula:

window_minutes = end_time - start_time\
usable_minutes = window_minutes \* utilization_target\
cycle_minutes = focus_minutes + break_minutes\
recommended_pomos = floor(usable_minutes / cycle_minutes)

Example:

Morning (08--12)

window = 240 minutes\
usable = 180 minutes\
cycle = 30 minutes

recommended = 6 pomos

Users may override recommendations.

------------------------------------------------------------------------

# Core Entities

## User Settings

focus_minutes\
break_minutes\
utilization_target (default 0.75)

Example:

focus_minutes = 25\
break_minutes = 5\
utilization_target = 0.75

------------------------------------------------------------------------

## Time Windows

User-defined daily windows.

Fields:

id\
user_id\
name\
start_time\
end_time\
enabled

------------------------------------------------------------------------

## Tasks (Parent Tasks)

Large tasks entered by the user.

Example:

Study AWS SAP\
Write blog article\
Learn Python

Fields:

id\
user_id\
title\
notes\
category\
target_pomos\
status\
created_at

------------------------------------------------------------------------

## Pomo Items

Pomo-sized work units.

Example:

Solve 20 SAP questions\
Review incorrect answers\
Write notes

Fields:

id\
user_id\
task_id\
title\
estimate_minutes\
window_id\
status\
created_by\
order_index\
created_at

------------------------------------------------------------------------

## Pomo Sessions

Tracks actual focus sessions.

Fields:

id\
user_id\
pomo_item_id\
session_type (focus \| break)\
started_at\
ended_at\
duration_sec\
interrupted\
created_at

------------------------------------------------------------------------

## Outcomes

Tracks the **actual output produced**.

Examples:

SAP questions: 25\
Blog article: 800 words\
Code: 200 lines

Fields:

id\
user_id\
task_id\
pomo_item_id\
value_text\
value_num\
unit\
created_at

------------------------------------------------------------------------

# Core Features (PoC)

1.  Task Creation
2.  AI Task Decomposition
3.  Daily Planning (Morning / Day / Night)
4.  Timer for focus sessions
5.  Outcome logging
6.  Daily and weekly dashboard

------------------------------------------------------------------------

# Recommended Tech Stack

Suggested stack:

Next.js\
PostgreSQL\
Prisma\
TailwindCSS

Optional:

Supabase\
OpenAI API

------------------------------------------------------------------------

# Philosophy

This tool is designed to answer:

"What did I actually produce today?"

Not just:

"How long did I work?"

------------------------------------------------------------------------

# License

MIT
