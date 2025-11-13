# GitHub Issue Label Reference

Use these labels to categorize and track issues effectively.

## Priority Labels (Required - Choose One)

| Label | Color | When to Use |
|-------|-------|-------------|
| `priority: high` | Red | Critical bugs, blockers, must-have features |
| `priority: medium` | Yellow | Important features, plan for soon |
| `priority: low` | Teal/Green | Nice to have, backlog items |

## Issue Type Labels (Required - Choose One)

| Label | When to Use |
|-------|-------------|
| `enhancement` | New features or feature requests |
| `bug` | Something isn't working correctly |
| `documentation` | Improvements to docs, README, or wiki |
| `question` | Further information or clarification requested |

## Status Labels (Optional)

| Label | When to Use |
|-------|-------------|
| `status: in-progress` | Currently being worked on |
| `status: needs-review` | Ready for code review or feedback |
| `status: blocked` | Blocked by dependencies or external factors |

## Community Labels (Optional)

| Label | When to Use |
|-------|-------------|
| `good first issue` | Good for newcomers or first-time contributors |
| `help wanted` | Extra attention or community input needed |

## Closing Labels

| Label | When to Use |
|-------|-------------|
| `duplicate` | This issue already exists elsewhere |
| `invalid` | This doesn't seem right or is off-topic |
| `wontfix` | Will not be worked on (by design) |

## Label Combinations

### ✅ Good Examples
- `enhancement` + `priority: high` + `status: in-progress`
- `bug` + `priority: high`
- `enhancement` + `priority: medium` + `good first issue`
- `documentation` + `priority: low`

### ❌ Avoid
- Multiple priority labels on one issue
- Multiple status labels on one issue
- Conflicting labels (e.g., `bug` + `enhancement`)

## Workflow Example

**1. New Issue Created**
\`\`\`
Labels: enhancement, priority: medium
\`\`\`

**2. Work Begins**
\`\`\`
Labels: enhancement, priority: medium, status: in-progress
\`\`\`

**3. Blocked**
\`\`\`
Labels: enhancement, priority: medium, status: blocked
Comment: Explain what's blocking progress
\`\`\`

**4. Ready for Review**
\`\`\`
Labels: enhancement, priority: medium, status: needs-review
\`\`\`

**5. Completed**
\`\`\`
Close issue with comment linking to merged PR
\`\`\`
