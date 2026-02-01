# Evening History Update

Prompt for Claude to execute during evening review to update task history.

---

## Input

- **Today's daily log**: `@daily/YYYY-MM-DD.md`
- **Current history**: `@memory/history.md`

---

## Instructions

### Step 1: Read the Daily Log

Locate and read these sections from today's daily log:
- `## Evening Review > ### Completed` - tasks checked off
- `## Evening Review > ### Not Completed` - tasks with decisions (Tomorrow/Defer/Delete)

### Step 2: Extract Task Data

For each task, extract:

| Field | How to Find |
|-------|-------------|
| Date | Today's date from filename |
| Task | Task description text |
| Category | Section where task appeared (Admin/Comms/Errands/Deep Work/Other) |
| Est Time | If noted in parentheses, e.g., "(15m)" |
| Actual | If noted in evening review |
| Completed | `Yes` if [x], `Partial`/`Deferred`/`Deleted` from Not Completed table |

### Step 3: Append to Completion Log

Add new rows to `memory/history.md` in the Completion Log table.
- One row per task
- Maintain chronological order (newest at bottom)
- Leave cells empty if data unavailable (don't guess)

### Step 4: Check Pattern Thresholds

Count entries and update "Patterns Observed" section if thresholds are met:

| Threshold | Action |
|-----------|--------|
| 5+ entries in one category | Add/update completion rate in "What Types Get Done?" |
| 10+ entries with Est and Actual | Add/update variance trend in "Time Estimate Accuracy" |
| Same task deferred 2+ times | Add to "What Gets Repeatedly Deferred?" with context |

### Step 5: Weekly Summary (If Applicable)

If today is Friday (or the last workday with entries this week):

1. Count deep work sessions completed this week
2. Calculate quick task completion rate
3. Note any notable patterns observed
4. Suggest adjustments for next week
5. Add new weekly summary section to `## Weekly Summaries`

---

## Output

Updated `memory/history.md` containing:
- New rows in Completion Log table
- Updated pattern observations (if thresholds met)
- New weekly summary (if end of week)

---

## Example

### Example Input (Daily Log Excerpt)

```markdown
### Completed
- [x] Deep work task: Draft project proposal
- [x] Reply to vendor email (10m)
- [x] Schedule dentist appointment

### Not Completed
| Task | Decision | Notes |
|------|----------|-------|
| Review budget spreadsheet | Tomorrow | Ran out of time |
| Call insurance company | Deferred to Monday | Office closed |
```

### Example Output (History Additions)

```markdown
| Date | Task | Category | Est Time | Actual | Completed? |
|------|------|----------|----------|--------|------------|
| 2024-01-15 | Draft project proposal | Deep Work | | | Yes |
| 2024-01-15 | Reply to vendor email | Comms | 10m | | Yes |
| 2024-01-15 | Schedule dentist appointment | Admin | | | Yes |
| 2024-01-15 | Review budget spreadsheet | Admin | | | Deferred |
| 2024-01-15 | Call insurance company | Admin | | | Deferred |
```

If "Call insurance company" was previously deferred on 2024-01-12, add to patterns:
```markdown
### What Gets Repeatedly Deferred?
- Call insurance company: Deferred 2x - may need specific time when office is open
```
