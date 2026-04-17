# ClickUp MCP Sync - Developer Guide (Generic)

## System Overview

ClickUp MCP Sync creates individual developer task journals for technical development work, providing:

- Personal task assignment tracking (individual developer focus)
- Technical focus (frontend/backend development only, excludes UX/UI)
- Co-assignment support (your responsibilities in shared tasks)
- Tag-based filtering (strict technical role separation)
- Clean sprint transitions (local cleanup, ClickUp data preserved)
- IDE integration (works with any MCP-compatible editor)

## Team Structure & Role Separation

**Technical Development Teams:**

- Frontend Development Team
- Backend Development Team
- Mixed Development Roles (frontend/backend)

**Non-Technical Teams (EXCLUDED):**
- UX/UI Design Team
- Product Management
- QA/Testing (unless tagged as technical tasks)

## Technical Task Folder Structure

```
task_journal/
└── current/                    # Active sprint only
    ├── frontend/               # Technical frontend development
    │   ├── [developer_name]_tasks.md
    │   └── [developer_name]_tasks.md
    ├── backend/                # Technical backend development
    │   ├── [developer_name]_tasks.md
    │   └── [developer_name]_tasks.md
    └── team_overview.md        # Technical sprint coordination
```

## Tag-Based Technical Filtering

**Frontend Development Filtering:**

- ✅ `frontend` tag - React, JavaScript, CSS, client-side code
- ✅ `bug` + `frontend` - Frontend bug fixes
- ✅ `feature` + `frontend` - Frontend features
- ❌ `ux/ui`, `design`, `cx` - Excluded (design team handles separately)

**Backend Development Filtering:**

- ✅ `backend` tag - APIs, databases, server-side logic
- ✅ `devops` + `backend` - Infrastructure/DevOps work
- ✅ `security` + `backend` - Security implementations
- ❌ Non-technical tasks (docs, meetings, planning) - Excluded

## Getting Started

### MCP Configuration

**For Zed Editor:**
Add this configuration to your `settings.json`:

```json
"ClickUp": {
  "command": "npx",
  "args": ["-y", "mcp-remote", "https://mcp.clickup.com/mcp"],
}
```

**For Cursor/VS Code:**
Follow ClickUp's official MCP setup guide: https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server

### Initial Setup

1. Configure your ClickUp workspace in MCP settings
2. Ensure you have appropriate permissions to read tasks
3. Test connection with a simple query

## Individual Developer Prompts

### For Frontend Developers:

```
Using ClickUp MCP, fetch ONLY tasks assigned to [developer_name] that are
tagged with "frontend" in [current_sprint].

Create personal journal: ./task_journal/current/frontend/[developer_name]_tasks.md

Include only [developer_name]'s frontend development tasks.
```

### For Backend Developers:

```
Using ClickUp MCP, fetch ONLY tasks assigned to [developer_name] that are
tagged with "backend" in [current_sprint].

Create personal journal: ./task_journal/current/backend/[developer_name]_tasks.md

Include only [developer_name]'s backend development tasks.
```

### For Sprint Discovery:

```
Using ClickUp MCP, discover all developers with technical tasks and create
individual journals organized by technical role.
```

## Data Verification Commands

### Check Task Origin and Freshness

```bash
# Verify current ClickUp status vs local journal
Using ClickUp MCP, compare my journal task [task_name] with current ClickUp data

# Check if task was updated by others
Using ClickUp MCP, show me tasks updated in ClickUp since [date]

# Real-time status verification
Using ClickUp MCP, fetch current status of task [task_id] from ClickUp
```

### Synchronization Confirmation

```bash
# Ensure working with current data
Using ClickUp MCP, refresh my journal with current ClickUp data

# Check for conflicting changes
Using ClickUp MCP, show recent task modifications with timestamps
```

## Individual Work Sync

**When you complete development work:**

```
Using ClickUp MCP, show me MY completed technical tasks that need status update

Using ClickUp MCP, I completed MY part of [shared_task]. Update MY status to [new_status]

Using ClickUp MCP, show me MY completed development work today
```

## IDE Integration Benefits

### Manual Development Workflow
- Access tasks directly in your coding environment
- Reference technical implementation details without context switching
- Copy code examples and file paths directly into your work

### AI Assistant Integration
- AI assistants can access your task requirements
- Use technical implementations as starting points
- Generate code based on assignment details

### Status Synchronization
- Update ClickUp status from IDE
- Maintain local journal accuracy
- Track individual progress

## Technical Journal Formatting

### Task Documentation Template

```markdown
### [Task Number]. [Task Name]
- ClickUp ID: [ID]
- Status: [Status]
- Priority: [Priority]
- Technical Focus: [Brief description]
- Tags: [tag1, tag2]

**Technical Implementation:**
```[language]
// Code implementation here
// Include file paths and function names
```

**Acceptance Criteria:**
- [Specific requirements]
- [Testing procedures]
```

### Individual Task Journal Structure

```markdown
# [Developer Name] - [Technical Role] Tasks - [Sprint]

**Technical Task Journal** | [Sprint] (Dates)

## Current Sprint Summary
- Total Technical Tasks: [Count]
- Status Distribution: [Detail breakdown]

## [Priority Level] TASKS

### 1. [Task Name] [PRIORITY LEVEL]
- **Technical Implementation:**
- **Acceptance Criteria:**
- **Notes:**

### 2. [Next Task] [PRIORITY LEVEL]
[Continue numbering...]
```

## Technical Focus Rules

1. **Your Technical Tasks Only** - System fetches only your technical assignments
2. **Your Development Part Only** - Co-assigned tasks show only your responsibilities
3. **Your Technical Status Only** - Sync only affects your technical task status
4. **Your Technical Journal Only** - Personal cleanup doesn't affect others
5. **Technical Sprint Only** - Fresh journals for each sprint

## Common Issues & Solutions

**Problem:** No technical tasks found
**Solution:** Verify task tags match your role (frontend/backend) and check assignee name

**Problem:** MCP connection failed  
**Solution:** Verify IDE configuration and ClickUp workspace access

**Problem:** Status sync failed
**Solution:** Ensure write permissions for ClickUp task updates

**Problem:** Task data appears outdated
**Solution:** Use data verification commands to fetch current ClickUp data

**Problem:** Someone else updated my task
**Solution:** Compare local journal with current ClickUp data and refresh as needed

## Best Practices

1. **Verify Data Freshness** - Always check if tasks changed before starting complex work
2. **Regular Sync** - Refresh journals daily or when status changes externally
3. **Focus on Technical Work** - Exclude meetings, documentation, non-coding tasks
4. **Clean Comments** - Keep discussion in task comments, technical details in journal
5. **Version Control** - Commit journal updates to track development decisions
6. **Sprint Boundaries** - Clean up old journals when new sprints begin

## Extension Ideas

This framework can be extended for:
- Custom role definitions beyond frontend/backend
- Automated testing integration
- Code review checklists
- Deployment tracking
- Personal productivity metrics

---

**Ready to implement?**

Start with:
```bash
Using ClickUp MCP, fetch my personal technical tasks
```

Configure for your team's specific needs and workflow preferences.

**License:** Feel free to adapt this guide for your team or project. This is a framework, not a rigid system.
