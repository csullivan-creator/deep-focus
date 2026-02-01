# History Tracking Workflow

Defines how completed tasks flow into `memory/history.md` and how patterns emerge.

---

## When History Updates Happen

- **Primary**: During evening review (daily) - Claude reads daily log and updates history
- **Optional**: Real-time logging after completing individual tasks

---

## What Gets Recorded

| Field | Values | Source |
|-------|--------|--------|
| Date | YYYY-MM-DD | Daily log filename |
| Task | Task name | Daily log task text |
| Category | Admin, Comms, Errands, Deep Work, Other | Task bundle section |
| Est Time | Minutes (e.g., 15m) | If noted in task |
| Actual | Minutes (e.g., 20m) | Evening review observation |
| Completed | Yes, Partial, Deferred, Deleted | Checkbox state + decision |

---

## How Patterns Emerge

### Category Completion Rates
- **Threshold**: 5+ entries in a category
- **Action**: Calculate and record completion rate (e.g., "Admin: ~85%")

### Time Estimate Accuracy
- **Threshold**: 10+ entries with both Est and Actual times
- **Action**: Calculate average variance (e.g., "Underestimate by 5-10 min")

### Repeatedly Deferred Tasks
- **Threshold**: Same task deferred 2+ times
- **Action**: Flag in "Repeatedly Deferred" section with context

### Weekly Summary
- **Trigger**: Last workday of week
- **Contents**: Deep work count, quick task rate, patterns, adjustments

---

## Data Flow

1. Daily log tasks marked [x] or left incomplete
2. Evening review: Claude reads daily log
3. Claude appends rows to history.md Completion Log
4. Claude checks pattern thresholds and updates if met
5. If end of week: Create weekly summary

---

## Rules

1. Never delete historical entries
2. Update same day as tasks completed
3. Preserve estimates even if actual time wasn't tracked
4. Flag deferred tasks without judgment
5. Weekly summaries are retrospective only
