# Ticketing System Documentation

## Overview
This repository uses GitHub Issues as a ticketing system with automated workflows and project management.

## Issue Types

### 🐛 Bug Report
Report defects or unexpected behavior.
- **Template**: Use the "Bug Report" template
- **Labels**: `bug`, `status: triage`
- **Priority**: Set via priority labels

### ✨ Feature Request
Propose new features or enhancements.
- **Template**: Use the "Feature Request" template
- **Labels**: `enhancement`, `status: triage`
- **Priority**: Set via priority labels

### ❓ Support Request
Ask questions or get help.
- **Template**: Use the "Support Request" template
- **Labels**: `question`, `status: triage`

## Labels

### Status
- `status: triage` - Needs review and assessment
- `status: backlog` - Accepted but not scheduled
- `status: ready` - Ready to be worked on
- `status: in-progress` - Currently being worked on
- `status: review` - Awaiting review
- `status: done` - Completed

### Priority
- `priority: low` - Can wait
- `priority: medium` - Normal priority
- `priority: high` - Should be done soon
- `priority: critical` - Must be done immediately

### Type
- `bug` - Bug report
- `enhancement` - Feature request or improvement
- `question` - Support or general question
- `documentation` - Documentation updates
- `chore` - Maintenance or refactoring

### Area
- `area: backend` - Backend related
- `area: frontend` - Frontend related
- `area: infrastructure` - Infrastructure/DevOps
- `area: security` - Security related
- `area: performance` - Performance related

## Workflow

1. **Create Issue**: Select appropriate template
2. **Triage**: Team reviews and assigns priority
3. **Planning**: Move to backlog or schedule
4. **Development**: Assign and update status to "in-progress"
5. **Review**: Move to "review" status
6. **Done**: Close issue when completed

## GitHub Project Board
View the [Project Board](../../projects) to see tickets organized by status.

## Best Practices

✅ **DO:**
- Use clear, descriptive titles
- Provide sufficient context and examples
- Link related issues
- Keep discussions focused
- Update status regularly

❌ **DON'T:**
- Create duplicate issues without checking existing ones
- Go off-topic in issue discussions
- Leave issues without updates
- Use issues for general chat (use Discussions instead)

## Auto-Labeling
Issues are automatically labeled with `status: triage` when created. Team members should review and apply appropriate labels during triage.

## Tips
- Use the **Projects** tab to track progress
- Use **Discussions** for questions and general topics
- Use **Milestones** to group related issues for releases
- Pin important issues to the repository