# Agent Automation Audit

A playbook for auditing a personal agent-automation estate: every scheduled
job, hook, and routine an AI agent runs for you. Written after auditing my
own estate and cutting it from 148 jobs to 84 in one pass.

The premise: bad agent output is usually a systems problem, not a model
problem. Automations accumulate. Jobs outlive the projects they served,
fail silently behind a login wall, or run at a pace nobody chose. Nobody
notices, because each one is small. The audit makes the whole estate visible
at once.

## The audit, step by step

### 1. Inventory everything
List every scheduled job, hook, and watcher: name, cadence, enabled or
disabled, last run, last success. Count total runs per day. Separate real
work runs from polling. You cannot cut what you cannot see, and the count
alone is usually a surprise.

### 2. Cut the corpses first
Disabled jobs for finished or killed projects are not harmless. They clutter
every review and get re-enabled by accident. Delete them. In my audit, 62
of 148 jobs were disabled leftovers from projects that no longer existed.

### 3. Find the silent failures
Rank enabled jobs by consecutive failed runs. Anything failing 3+ runs in a
row is not "having a bad day"; it is broken or blocked, and every further
run is wasted work and, on login walls, lockout risk. Fix it, pause it, or
delete it. Never let a known-broken job keep firing daily.
(See the job-health gate in [proof-gates](https://github.com/boltdog8982/proof-gates).)

### 4. Check pace against intent
Compare what each routine actually does per day against the pace you chose.
Drift is quiet: a routine set to run twice a day ends up with three slots,
a weekly check becomes daily. Volume that outruns verification is how
quality dies.

### 5. Question the polling
High-frequency checks that almost never find anything are a tax on attention
and compute. Ask of each one: what changes because this ran? If the answer
is "usually nothing," slow it down or make it event-driven.

### 6. Close every loop
Anything left standing gets an owner, a source-of-truth check, and a stale
warning. A job that reports "handled" without proof is a rumor with a
schedule.

## Rules that came out of it

- Verification is a script that can fail, not prose that says "checked."
- A failed login or upload gets one retry, then a platform-outage check,
  then a human. Never burn attempts against a wall.
- Corrections become guardrails the same day, written where the next run
  will read them.
- Reports count shipped things only: posted, finished, or paid. Documents
  and tests do not count unless they changed something that shipped.
- Start with nothing. Every automation has to earn its slot back.

## The one-line version

Audit the estate like an operator, not a collector: inventory, cut corpses,
surface silent failures, match pace to intent, and give everything left a
loop that can prove it worked.
