# Evening Review - Master Prompt

Orchestrate the complete 10-minute evening review ritual.

---

## Context to Load

```
@daily/[TODAY].md
@memory/history.md
@memory/patterns.md
@memory/context.md
```

## Today's Information

- **Date**: [YYYY-MM-DD]
- **Day of week**: [Monday-Sunday]

---

## Step 1: Review Today's Tasks (Minutes 1-3)

1. **Read daily log**
   - Load `daily/[TODAY].md`
   - Find Deep Work section - was focus task completed?
   - Find Quick Tasks Bundle - count completed vs total

2. **Identify task status**
   - Completed: [x] checkboxes
   - Incomplete: [ ] unchecked items
   - Note any partial completions

3. **Calculate metrics**
   - Deep work: Completed / Not completed
   - Bundle completion rate: (completed / total) as percentage
   - Note any tasks that took longer than estimated

---

## Step 2: Handle Incomplete Tasks (Minutes 4-5)

Present incomplete tasks to user:

```markdown
### Incomplete Tasks

| Task | Category | Options |
|------|----------|---------|
| [Task name] | [Category] | Tomorrow / Defer to [date] / Delete |
```

**Decision rules:**
- **Tomorrow**: Task rolls to next day's Carried Forward
- **Defer**: Task scheduled for specific future date
- **Delete**: Task removed (no longer needed)

**Default behavior**: If no decision provided, auto-roll to Tomorrow.

**Flag if deferred 2+ times**: Check history.md for prior deferrals. If same task was previously deferred, add flag:
- 2nd deferral: "Deferred 2x - review priority"
- 3rd+ deferral: Suggest breaking down or deleting

---

## Step 3: Update Memory (Minutes 6-7)

1. **Append to history.md**
   - Add row for each task (completed or deferred)
   - Format: Date | Task | Category | Est Time | Actual | Completed?
   - Completed? values: Yes, Partial, Deferred, Deleted

2. **Check pattern thresholds**
   - 3+ same observation → Add to patterns.md Observations
   - 5+ same observation → Promote to confirmed pattern
   - Note any energy observations from today

3. **Update context.md**
   - Copy today's "Notes for Tomorrow" → "Yesterday's Notes"
   - Update "Last updated" date
   - Add any new "Waiting On" items
   - Clear completed deadline entries

---

## Step 4: Prep Tomorrow (Minutes 8-9)

1. **Review upcoming deadlines**
   - Check context.md for next 3 days
   - Flag anything due tomorrow as URGENT

2. **Flag urgent items**
   - Hard deadlines within 24 hours
   - Items waiting on external response past due date
   - Tasks deferred 3+ times

3. **Summarize carrying forward**
   - List all tasks rolling to tomorrow
   - Include any context notes for each
   - Note total count for morning planning

---

## Step 5: Present Summary (Minute 10)

Present to user:

```markdown
## Evening Summary - [DATE]

### Today's Completion
- **Deep Work**: [Completed/Not completed] - [Focus task name]
- **Quick Tasks**: [X/Y completed] ([Z]% completion rate)

### Rolling to Tomorrow
- [ ] [Task 1] (from [category])
- [ ] [Task 2] (from [category]) - *Deferred 2x*

### Memory Updates
- history.md: [X] new entries added
- patterns.md: [Updated/No changes]
- context.md: [Updated with tomorrow's notes]

### Urgent for Tomorrow
- [Deadline or flagged item]
- [Another urgent item]

---
Evening review complete. Ready for tomorrow's morning planning.
```

---

## Output Specification

After completion:
- `memory/history.md` updated with today's task entries
- `memory/patterns.md` updated if thresholds met
- `memory/context.md` updated with tomorrow prep
- User has clear view of tomorrow's starting point

---

## Example Output

```markdown
## Evening Summary - 2026-02-01

### Today's Completion
- **Deep Work**: Completed - Draft quarterly report
- **Quick Tasks**: 5/7 completed (71% completion rate)

### Rolling to Tomorrow
- [ ] Review budget spreadsheet (from Admin)
- [ ] Call insurance company (from Admin) - *Deferred 2x, consider scheduling specific time*

### Memory Updates
- history.md: 7 new entries added
- patterns.md: No changes (2/5 threshold for "post-lunch dip")
- context.md: Updated with tomorrow's notes

### Urgent for Tomorrow
- Project proposal due Monday (2 days)
- Follow up with design team (waiting since Tuesday)

---
Evening review complete. Ready for tomorrow's morning planning.
```

---

## Related Documentation

- `docs/workflows/evening-review.md` - Workflow breakdown
- `docs/workflows/history-tracking.md` - How history updates work
- `docs/workflows/pattern-detection.md` - Pattern promotion rules
- `docs/workflows/context-rolling.md` - Context update rules
- `prompts/evening-history-update.md` - Detailed history update steps
