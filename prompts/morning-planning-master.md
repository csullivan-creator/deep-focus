# Morning Planning - Master Prompt

Orchestrate the complete 10-minute morning planning ritual.

---

## Context to Load

```
@memory/context.md
@memory/patterns.md
@memory/recurring.md
@memory/history.md
```

## Today's Information

- **Date**: [YYYY-MM-DD]
- **Day of week**: [Monday-Sunday]

---

## Step 1: Read Memory (Minutes 1-3)

1. **Load context.md**
   - Extract yesterday's notes
   - Identify active projects
   - Check upcoming deadlines (next 7 days)
   - Find current priorities (top 3)

2. **Load patterns.md**
   - Find peak focus hours for deep work block
   - Identify low-energy periods for bundle timing
   - Note any weekly patterns for today's day

3. **Load recurring.md**
   - Collect daily tasks
   - Add day-specific tasks (Monday, Friday, etc.)
   - Check monthly tasks if 1st, 15th, or last day
   - Note skippable vs required tasks

4. **Check history.md**
   - Find incomplete tasks from yesterday
   - Identify tasks deferred to today

---

## Step 2: Generate Daily Log (Minutes 4-6)

1. Create `daily/[DATE].md` using `templates/daily-log.md`

2. **Set "Today's Focus"**
   - Pull top priority from context.md
   - This becomes the deep work task

3. **Build Quick Tasks Bundle**
   - Add recurring tasks (by category)
   - Add carried-forward incomplete tasks
   - Apply time-based bundling (<=15 min -> bundle)
   - Order by category: Admin > Comms > Errands > Other

4. **Calculate Totals**
   - Sum each category
   - Add 5-minute buffer
   - Check thresholds (warn if > 60 min, split if > 90 min)

---

## Step 3: Set Deep Work Block (Minutes 7-8)

1. Read peak focus hours from patterns.md
2. Set 3-hour protected block within peak hours
3. Verify no conflicts with deadlines
4. Format: **"Deep Work: [start] - [end]"**

**Protection rules:**
- No quick tasks during this block
- Bundle runs AFTER deep work
- Conflicts require explicit user decision

---

## Step 4: Present Plan (Minutes 9-10)

Present to user:

```markdown
## Today's Plan - [DATE]

### Deep Work Block
**[START TIME] - [END TIME]** (3 hours protected)

**Focus**: [Primary task from context priorities]
**Why today**: [Rationale from context or deadline]

### Quick Tasks Bundle (~XX min)
*After deep work, around [BUNDLE TIME]*

**Admin** (~XX min)
- [ ] Task (X min)

**Comms** (~XX min)
- [ ] Task (X min)

**Errands** (~XX min)
- [ ] Task (X min)

### Warnings
- [Any overdue items]
- [Any conflicts]
- [Bundle > 60 min warning]

---
Ready to start, or would you like to adjust?
```

---

## Output Specification

After user approval:
- `daily/[DATE].md` created and populated
- `context.md` "Yesterday's Notes" cleared (content moved to Carried Forward)
- Plan is locked for execution

---

## Example Output

```markdown
## Today's Plan - 2026-02-01

### Deep Work Block
**9:00 AM - 12:00 PM** (3 hours protected)

**Focus**: Complete quarterly report draft
**Why today**: Due Monday, need review time

### Quick Tasks Bundle (~48 min)
*After deep work, around 2:00 PM*

**Admin** (~25 min)
- [ ] Process inbox to zero (10 min)
- [ ] Review week's priorities and deadlines (10 min)
- [ ] Team sync prep - review agenda (5 min)

**Comms** (~15 min)
- [ ] Respond to urgent messages (10 min)
- [ ] Follow up with design team (5 min)

**Errands** (~8 min)
- [ ] Pick up package from mailroom (8 min)

### Warnings
- Bundle under 60 min threshold - good to go
- Friday weekly review due today (included in Admin)

---
Ready to start, or would you like to adjust?
```

---

## Related Documentation

- `docs/workflows/morning-planning.md` - Workflow breakdown
- `docs/workflows/time-based-bundling.md` - Bundle rules
- `docs/workflows/context-categories.md` - Category definitions
- `docs/workflows/recurring-tasks.md` - Recurring task handling
- `templates/daily-log.md` - Daily log template
