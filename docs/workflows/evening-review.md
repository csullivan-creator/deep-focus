# Evening Review Workflow

A 10-minute ritual performed at the end of each workday to capture progress and prepare for tomorrow.

## The 10-Minute Evening Ritual

### Minutes 1-3: Task Review

Claude reads today's daily log and assesses completion:

1. **Review daily log** - Read `daily/YYYY-MM-DD.md`
2. **Mark completed tasks** - Identify all [x] checkboxes
3. **Identify incomplete tasks** - Find unchecked [ ] items
4. **Calculate metrics** - Bundle completion rate (completed / total)

### Minutes 4-5: Incomplete Task Decisions

For each incomplete task, user selects one option:

| Option | Action |
|--------|--------|
| **Tomorrow** | Roll task to tomorrow's daily log |
| **Defer** | Schedule for specific future date |
| **Delete** | Remove from system (no longer needed) |

If no decision provided, **auto-roll to Tomorrow** as default.

### Minutes 6-7: Memory Updates

Claude updates memory files based on today's outcomes:

1. **history.md** - Append completed/deferred tasks to Completion Log
2. **patterns.md** - Check thresholds (3+ observations, 5+ confirmations)
3. **context.md** - Copy "Notes for Tomorrow" to "Yesterday's Notes"

### Minutes 8-9: Tomorrow Prep

Claude prepares context for morning planning:

1. **Review upcoming deadlines** - Check next 3 days
2. **Flag urgent items** - Mark anything due tomorrow or overdue
3. **Summarize carrying forward** - List rolled tasks with context

### Minute 10: Close Out

Claude presents evening summary and confirms updates complete:

1. Show today's completion metrics
2. List tasks rolling to tomorrow
3. Note any pattern updates made
4. Confirm memory files updated

---

## Auto-Roll Rules

### Default Behavior

- Incomplete tasks with no decision **auto-roll to tomorrow**
- No manual intervention required for rollover
- Tasks appear in tomorrow's "Carried Forward" section

### Defer Flag Threshold

| Deferrals | Action |
|-----------|--------|
| 1st time | Task rolls normally |
| 2nd time | Flag added: "Deferred 2x - review priority" |
| 3rd+ time | Suggest: Delete, break down, or schedule specific day |

Repeatedly deferred tasks indicate friction - may need different approach.

---

## Quick Reference

```
Minutes 1-3:  Review log, mark complete, calculate metrics
Minutes 4-5:  Decide incomplete fate (Tomorrow/Defer/Delete)
Minutes 6-7:  Update history.md, patterns.md, context.md
Minutes 8-9:  Check deadlines, flag urgent, prep tomorrow
Minute 10:   Present summary, confirm close out
```

**Key files:** `daily/[TODAY].md`, `memory/history.md`, `memory/patterns.md`, `memory/context.md`

**Output:** Updated memory files, ready for tomorrow's morning planning
