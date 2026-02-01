# Context Categories

Quick tasks are grouped by context to minimize mental switching and enable batch processing.

## Categories

### Admin
Emails, paperwork, scheduling, bills, forms, filing, applications.
*Best done at desk with computer access.*

### Comms
Messages, calls, follow-ups, replies, check-ins, coordination.
*Benefits from conversation momentum - do consecutively.*

### Errands
Physical tasks, pickups, deliveries, in-person actions, buying items.
*May require leaving desk or home. Batch by location when possible.*

### Other
Miscellaneous quick tasks that don't fit the above categories.
*Catch-all for one-off items.*

## Category Assignment Rules

### User-Specified
User can explicitly set category when adding a task: "add to comms: call dentist"

### Auto-Inference
When no category specified, Claude infers from task description:

| Keywords | Category |
|----------|----------|
| email, schedule, form, pay, file, bill, paperwork | Admin |
| call, message, reply, follow up, text, check in | Comms |
| pick up, drop off, go to, buy, get, return | Errands |
| *(none matched)* | Other |

### Recurring Tasks
Recurring tasks define their category in `memory/recurring.md`.

## Bundling Order

Within the Quick Tasks bundle, categories appear in this order:

1. **Admin** - Can batch-process at desk
2. **Comms** - Natural conversation flow
3. **Errands** - May require leaving desk
4. **Other** - Catch-all last

This order minimizes context switches: desk work first, then communication, then physical tasks.

## When to Break Category Order

- **Time-sensitive tasks** trump category order (marked with `*time-sensitive*`)
- **User preference** - manual reordering always respected
- **Location batching** - errands near each other group together regardless of order
