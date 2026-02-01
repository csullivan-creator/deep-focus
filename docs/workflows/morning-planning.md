# Morning Planning Workflow

A 10-minute ritual performed first thing each morning, before starting any work.

## The 10-Minute Morning Ritual

### Minutes 1-3: Context Loading

Claude reads memory files to understand current state:

1. **context.md** - Yesterday's notes, active projects, upcoming deadlines
2. **patterns.md** - Optimal deep work timing (peak focus hours)
3. **recurring.md** - Tasks scheduled for today (daily + day-specific)
4. **history.md** - Incomplete tasks from previous days

### Minutes 4-6: Daily Log Generation

Claude creates the day's log from template:

1. Create `daily/YYYY-MM-DD.md` using `templates/daily-log.md`
2. Set "Today's Focus" from context.md priorities
3. Copy recurring tasks into Quick Tasks Bundle (by category)
4. Add carried-forward incomplete tasks from history
5. Apply context categories: Admin > Comms > Errands > Other
6. Calculate bundle time totals per category

### Minutes 7-8: Deep Work Protection

Claude confirms the protected block:

1. Read peak focus hours from patterns.md
2. Set 3-hour protected deep work block
3. Verify no conflicts with deadlines
4. Display: **"Deep Work: [start time] - [end time]"**

### Minutes 9-10: User Review

Claude presents the generated plan:

1. Show Today's Focus (deep work priority)
2. Show Deep Work Block timing
3. Show Quick Tasks Bundle (with category totals)
4. Show any warnings (overdue items, conflicts, bundle > 60 min)
5. Ask: "Ready to start, or would you like to adjust?"

User can: **approve**, **modify**, **add tasks**, or **defer tasks**.

Once approved, the day begins.

---

## Deep Work Protection Rules

### The 3-Hour Sacred Block

- Deep work block is **protected** (minimum 3 hours)
- No quick tasks during this time
- No interruptions except true emergencies

### Scheduling Rules

- Quick tasks bundle runs **AFTER** deep work completes
- Bundle timing aligns with low-energy periods (typically early afternoon)
- Reference patterns.md for optimal bundle timing

### Conflict Handling

| Conflict Type | Response |
|---------------|----------|
| Meeting during deep work | Warn user, suggest reschedule |
| Deadline during deep work | Allow override, log interruption |
| Emergency | Require explicit user confirmation |

### Override Protocol

Emergency override requires:
1. User explicitly confirms the interruption
2. Interruption is logged in daily notes
3. Deep work block resumes or reschedules after

---

## Quick Reference

```
Minutes 1-3:  Load context, patterns, recurring, history
Minutes 4-6:  Generate daily log from template
Minutes 7-8:  Confirm 3-hour deep work block
Minutes 9-10: Present plan, get user approval
```

**Key files:** `memory/context.md`, `memory/patterns.md`, `memory/recurring.md`, `memory/history.md`

**Output:** `daily/YYYY-MM-DD.md` populated and approved
