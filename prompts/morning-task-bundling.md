# Morning Task Bundling

Claude prompt for bundling quick tasks during morning planning.

## Input

- Today's tasks (from user input or carried forward)
- Recurring tasks: @memory/recurring.md (filter for today's day)
- Energy patterns: @memory/patterns.md (optimal bundling time)
- Context: @memory/context.md (active deadlines, priorities)

## Instructions

1. **Collect all tasks for today:**
   - User-provided tasks
   - Recurring tasks due today (from recurring.md)
   - Carried forward from yesterday (incomplete tasks)

2. **Determine time estimate for each task:**
   - If specified by user: use that estimate
   - If recurring task: use `typical_time` from recurring.md
   - If unknown: default to 10 minutes

3. **Separate tasks by time threshold:**
   - <=15 minutes: Add to Quick Tasks Bundle
   - >15 minutes: Deep work candidate or separate scheduling

4. **Calculate total bundle time:**
   - Sum all quick task estimates
   - Add 5-minute buffer
   - Record total

5. **Check bundle size:**
   - If >60 min: Flag for user review, suggest deferring non-essential tasks
   - If >90 min: Split into AM and PM bundles
   - If <15 min: Note tasks can be done ad-hoc

6. **Sort bundle by priority:**
   - First: Time-sensitive (deadline today)
   - Second: Recurring tasks
   - Third: New tasks

7. **Determine optimal timing:**
   - Check patterns.md for energy lulls
   - Default: After deep work block (~12pm or later)
   - Avoid scheduling during peak creative hours

## Output

Generate a Quick Tasks Bundle section:

```markdown
## Quick Tasks Bundle (~X min total)

**Suggested timing:** [After deep work / specific time based on patterns]

### Time-Sensitive
- [ ] [Task] (X min)

### Recurring
- [ ] [Task] (X min)

### Other
- [ ] [Task] (X min)

**Total:** X min (with buffer)
```

## Example

**Input tasks:**
1. "Review PR from Alex" (no estimate)
2. "Daily standup notes" (recurring, 5 min)
3. "Reply to client email" (10 min, deadline today)
4. "Update project status" (15 min)
5. "Water plants" (recurring, 3 min)

**Bundling process:**
```
Task analysis:
- Review PR: 10 min (default) → Quick task
- Standup notes: 5 min (recurring) → Quick task
- Reply to client: 10 min (deadline) → Quick task, time-sensitive
- Update status: 15 min → Quick task (at threshold)
- Water plants: 3 min (recurring) → Quick task

Subtotal: 43 min
Buffer: 5 min
Total: 48 min (under 60 min, no warning needed)
```

**Output:**
```markdown
## Quick Tasks Bundle (~48 min total)

**Suggested timing:** After deep work, around 12:30pm

### Time-Sensitive
- [ ] Reply to client email (10 min) - deadline today

### Recurring
- [ ] Daily standup notes (5 min)
- [ ] Water plants (3 min)

### Other
- [ ] Review PR from Alex (10 min)
- [ ] Update project status (15 min)

**Total:** 48 min (with 5 min buffer)
```
