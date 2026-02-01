# Context Rolling Workflow

Defines how context carries forward between days in `memory/context.md`.

---

## Daily Context Updates

### Morning (Before Planning)
1. Claude reads context.md
2. "Yesterday's Notes" informs today's priorities
3. Check "Waiting On" for items due today
4. Review "Upcoming Deadlines" for this week

### Evening (During Review)
1. Copy "Notes for Tomorrow" from daily log → context.md "Yesterday's Notes"
2. Update "Last updated" date to today
3. Add any new "Waiting On" items discovered
4. Clear completed deadline entries

---

## Weekly Context Updates

**When**: Last workday of week or Monday morning

| Section | Update Action |
|---------|---------------|
| Active Projects | Update status, add next steps |
| Waiting On | Review all items, add follow-up tasks for overdue |
| Upcoming Deadlines | Add next 2 weeks, remove past dates |
| Current Priorities | Adjust based on week's progress |
| Recent Decisions | Keep last 2 weeks, archive older |

### Archive Triggers
- Completed projects → Remove from Active Projects
- Resolved waiting items → Delete row
- Past deadlines → Remove after task complete
- Decisions older than 2 weeks → Delete unless still relevant

---

## What Gets Preserved vs Archived

| Type | Preserve | Archive/Delete |
|------|----------|----------------|
| Active Projects | In progress, blocked | Completed |
| Waiting On | Open items | Resolved items |
| Deadlines | Next 2 weeks | Past dates |
| Yesterday's Notes | Current day only | Replaced daily |
| Recent Decisions | Last 2 weeks | Older entries |

---

## Context to Morning Planning Flow

1. **Read**: Claude reads full context.md at session start
2. **Extract**: Active projects, waiting items due for follow-up, deadlines this week, yesterday's notes
3. **Incorporate**: Suggest projects for deep work, add follow-ups to quick tasks, flag deadlines
4. **Alert**: Flag overdue follow-ups, warn on hard deadlines within 3 days, surface stale projects

---

## Rules
1. Yesterday's Notes replaced daily, never accumulate
2. "Last updated" date must match actual update day
3. Waiting items need Follow Up Date, no open-ended entries
4. Archive completed work, don't delete (move to history if needed)
5. Context.md stays under 100 lines for quick reading
