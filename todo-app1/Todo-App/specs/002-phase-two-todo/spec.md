# Specification: Phase II - File-Based Persistence

## 1. Vision

This specification outlines the transition from an in-memory task management system to one with file-based persistence. The core goal is to ensure that a user's tasks are not lost when the application is closed and are available in subsequent sessions.

## 2. User Stories & Acceptance Criteria

### Story 1: Automatic Loading of Tasks

- **As a user**, I want the application to automatically load my saved tasks when it starts up.
- **So that** I can immediately see and interact with my previous to-do list.

#### Acceptance Criteria:

- ✅ **AC-1.1**: On application start, the system checks for a file named `tasks.json` in the root directory.
- ✅ **AC-1.2**: If `tasks.json` exists and contains valid JSON, the tasks are loaded into the application's memory. The `next_id` counter is initialized to be one greater than the highest existing task ID.
- ✅ **AC-1.3**: If `tasks.json` does not exist or is empty, the application starts with an empty task list and `next_id` is initialized to 1.
- ✅ **AC-1.4**: If `tasks.json` is corrupted or not valid JSON, the application should handle the error gracefully (e.g., by starting with an empty list and printing a warning) instead of crashing.

### Story 2: Automatic Saving of Tasks

- **As a user**, I want the application to automatically save my tasks after every change I make.
- **So that** I don't have to worry about manually saving my data and can be confident that my changes are persisted.

#### Acceptance Criteria:

- ✅ **AC-2.1**: After a new task is successfully added, the entire task list is saved to `tasks.json`.
- ✅ **AC-2.2**: After a task's description is successfully updated, the entire task list is saved to `tasks.json`.
- ✅ **AC-2.3**: After a task is successfully deleted, the entire task list is saved to `tasks.json`.
- ✅ **AC-2.4**: After a task's completion status is toggled, the entire task list is saved to `tasks.json`.
- ✅ **AC-2.5**: The `tasks.json` file is written in a human-readable format (pretty-printed with an indent of 4).

## 3. Scope & Boundaries

### In Scope:

- All functionality from Phase I.
- Reading tasks from a local `tasks.json` file.
- Writing tasks to a local `tasks.json` file.
- Graceful handling of file-not-found and file-corrupted errors.

### Out of Scope:

- Any form of database storage.
- User accounts or multi-user functionality.
- Web APIs or network features.
- A graphical user interface (GUI).
- Manual "Save" or "Load" menu options; persistence must be automatic.

## 4. Technical Requirements

- **Storage Format**: JSON.
- **File Name**: `tasks.json`.
- **Dependencies**: The implementation must only use the Python standard library (`json`, `os`).
- **Phase Isolation**: The new code should be in a separate file (`todo_phase2.py`) to keep it isolated from Phase I.
