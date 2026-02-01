# Time-Based Task Bundling

Rules for grouping quick tasks into efficient bundles.

## Time Thresholds

| Task Type | Time Estimate | Handling |
|-----------|---------------|----------|
| Quick task | <=15 minutes | Bundle together |
| Deep work task | >15 minutes | Schedule in deep work block |
| Unknown estimate | Default 10 min | Treat as quick task |

## Bundling Rules

**Bundle Formation:**
- Combine all quick tasks (<=15 min) into a single "Quick Tasks" block
- Total bundle time = sum of estimates + 5 min buffer
- Maximum bundle: 90 minutes (if exceeded, split into AM/PM bundles)
- Minimum bundle: 15 minutes (if smaller, tasks can be done ad-hoc)

**Example Calculation:**
```
Task A: 10 min
Task B: 5 min
Task C: 15 min
Task D: 8 min
─────────────
Subtotal: 38 min
Buffer: 5 min
Bundle Total: 43 min
```

## Time Budget Calculation

**Morning check:**
1. Sum all quick task estimates
2. Add 5-minute buffer
3. Compare against thresholds

**Thresholds:**
- Bundle > 60 min: Warn user, suggest deferring non-essential tasks
- Bundle > 90 min: Split into AM bundle and PM bundle
- Bundle < 15 min: Tasks can be done ad-hoc (no formal bundle needed)

**Display format:** "Quick Tasks Bundle: ~X min total"

## Priority Within Bundle

Execute tasks in this order:

1. **Time-sensitive** - Has deadline today (must complete)
2. **Recurring** - Committed rhythm tasks from recurring.md
3. **New tasks** - Can be deferred if bundle runs over

## When Bundles Run

**Primary timing:** After deep work block completes (protect the 3 hours)

**Alternative timing:** During energy lull periods
- Reference patterns.md for low-energy windows
- Typically early afternoon (post-lunch)
- Avoid bundling during peak creative hours

## Quick Reference

```
Quick task: <=15 min → Bundle
Deep work: >15 min → Schedule separately
Unknown: 10 min default

Max bundle: 90 min (split if exceeded)
Min bundle: 15 min (ad-hoc if smaller)
Warning: >60 min (defer some tasks)
```
