# Pattern Detection Workflow

Defines how energy observations become confirmed patterns in `memory/patterns.md`.

---

## Data Sources

| Source | Location | When Captured |
|--------|----------|---------------|
| Energy Observations | Daily log "Energy Observations" section | Evening review |
| Task timing | Completion times vs scheduled times | Evening review |
| Deep work notes | Success/failure of focus blocks | Evening review |

---

## Pattern Detection Rules

### Observation Lifecycle
1. **Single observation** - Note in daily log, not yet tracked
2. **3+ occurrences** - Add to patterns.md Observations section with dates
3. **5+ occurrences** - Promote to confirmed pattern in appropriate section
4. **Contradicting data** - Note as exception; don't remove pattern yet
5. **Not observed 2+ weeks** - Mark as "needs verification"

### Promotion Criteria
- Same observation noted on 5 different days
- Consistent across different contexts (not just one project)
- No significant contradictions in recent data

---

## Pattern Categories

| Category | Examples | Patterns Section |
|----------|----------|------------------|
| Time-of-day | Peak focus hours, admin times, energy dips | Time-of-Day Patterns |
| Weekly | Best deep work days, meeting-heavy days | Weekly Patterns |
| Contextual | Post-meeting focus, post-lunch energy | Observations (until promoted) |

---

## Update Triggers

### Weekly (Sunday/Monday Review)
- Review all observations from past week
- Count occurrences of repeated patterns
- Promote observations that hit 5+ threshold
- Update Pattern Summary if new patterns confirmed

### Monthly (First Monday)
- Review all confirmed patterns
- Archive patterns not observed in 4+ weeks
- Check "needs verification" items

---

## How Patterns Inform Planning

### Morning Planning Usage
1. Claude reads Pattern Summary before generating plan
2. Suggests deep work timing aligned with peak focus hours
3. Schedules admin tasks during "good for admin" periods
4. Warns against important tasks during known low energy times

### Example Applications
- Peak focus 9-11am → Schedule deep work block here
- Energy dip 2-3pm → Bundle easy admin tasks
- Tuesdays meeting-heavy → Avoid deep work, plan admin day

---

## Rules
1. Date all observations for tracking frequency
2. Require evidence before promoting patterns
3. Keep contradictions noted, not hidden
4. Stale patterns get verified, not auto-deleted
5. Pattern Summary stays concise (4-5 lines max)
