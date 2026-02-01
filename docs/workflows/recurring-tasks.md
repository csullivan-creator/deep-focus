# Recurring Tasks Workflow

Defines how recurring task definitions in `memory/recurring.md` populate daily logs.

---

## How Recurring Tasks Populate Daily Logs

1. **Morning Planning**: Claude reads `memory/recurring.md`
2. **Date Check**: Claude determines today's day of week, date of month, and quarter
3. **Task Selection**: Claude copies matching tasks into daily log's Quick Tasks Bundle
4. **Categorization**: Tasks placed in appropriate context category (Admin, Comms, etc.)

---

## Frequency Types

| Type | Schedule | Example |
|------|----------|---------|
| Daily | Every day | "Check calendar" |
| Weekly | Specific days | "Monday: Team sync prep" |
| Monthly | Specific dates | "1st: Review bills" |
| Quarterly | Specific months | "Q1 (January): Set quarterly goals" |

---

## Handling Skipped Recurring Tasks

| Situation | Action |
|-----------|--------|
| Missed yesterday | Task appears again today |
| Missed 2 consecutive days | Flag for review (wrong frequency?) |
| Marked "skippable" | Does not roll forward |

### Skippable Tasks
Some recurring tasks are informational or flexible. Mark these as "skippable" in recurring.md notes. Examples:
- Weekly desk cleanup (nice to do, not critical)
- Mid-week progress check (can combine with Friday review)

---

## Adding/Removing Recurring Tasks

| Action | User Command |
|--------|--------------|
| Add | "Make X a weekly task on Mondays" |
| Remove | "Remove X from recurring" |
| Modify | "Change X from weekly to daily" |

Claude updates `memory/recurring.md` accordingly.

---

## Integration with Task Bundling

1. **Category Inheritance**: Recurring tasks inherit their context category from recurring.md
2. **Time Estimates**: Estimates in recurring.md inform bundle timing calculations
3. **Bundle Order**: Daily tasks bundled first, then day-specific tasks (weekly, monthly, quarterly)

---

## Data Flow

```
recurring.md → Morning Planning → Daily Log Quick Tasks → Evening Review → history.md
```

1. Task defined in recurring.md with frequency, category, and time estimate
2. Morning planning pulls matching tasks into daily log
3. User completes tasks throughout day
4. Evening review records completion in history.md
5. Skip patterns inform adjustments to recurring.md

---

## Rules

1. Always include time estimate and category in recurring.md
2. Check recurring.md during morning planning, not ad-hoc
3. Respect skip handling rules for missed tasks
4. Update recurring.md when user requests changes
5. Flag tasks with 2+ consecutive skips for frequency review
