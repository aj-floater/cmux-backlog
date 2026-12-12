# cmux-backlog

The Backlog.md task board, built into cmux so Archie can see and act on the agents' tasks without leaving the multiplexer.

## Language

**Board**:
The Backlog.md task board of one **Project**: its tasks in columns by status.
_Avoid_: Backlog, kanban, task list

**Board view**:
The way the **Board** is shown in cmux: it fills everything except the sidebar, and toggling it off puts back exactly what was there.
_Avoid_: Pop-up, overlay, board screen, board tab

**Board button**:
The sidebar button that opens and closes the **Board view**, showing how many **Needs-you items** are waiting.
_Avoid_: Board tab, board row

**Project**:
The Backlog.md project above the active pane's folder; it decides which **Board** opens.
_Avoid_: Workspace, repo

**Lane agent**:
An agent whose cmux tab name matches a task's assignee, so the **Board** can link a task and its agent.
_Avoid_: Worker, assignee agent

**Needs-you item**:
Something on the **Board** waiting for Archie: a **Lane agent**'s question, a task at To Review, or an answer to his comment.
_Avoid_: Notification, alert, attention item
