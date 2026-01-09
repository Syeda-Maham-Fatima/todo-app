# Todo App - Evolution of Todo Project

A progressively evolving task management application built following Spec-Driven Development (SDD) principles.

## Phase I: In-Memory Todo CLI ✅

Phase I delivers a simple, single-user console application for task management with in-memory storage.

### Quick Start

```bash
# Run the application
python src/todo_phase1.py
```

## Phase II: File-Based Persistence ✅

Phase II enhances the application with file-based persistence, ensuring that tasks are saved between sessions.

### Features

- ✅ **Load from File** - Automatically loads tasks from `tasks.json` on startup
- ✅ **Save to File** - Saves the full task list to `tasks.json` after every change
- ✅ **JSON Format** - Uses a clean, human-readable JSON structure

### Quick Start

```bash
# Run the application
python src/todo_phase2.py
```

### Project Structure

```
Todo-App/
├── src/
│   ├── todo_phase1.py          # Phase I implementation
│   └── todo_phase2.py          # Phase II implementation
├── specs/
│   ├── 001-phase-one-todo/     # Phase I artifacts
│   └── 002-phase-two-todo/     # Phase II artifacts
├── history/
│   └── prompts/                # Development history (PHRs)
├── .specify/
│   ├── memory/
│   │   └── constitution.md     # Project governance
│   └── templates/              # SDD templates
├── .gitignore
└── README.md
```

### Testing

Phase I includes comprehensive manual testing scenarios:
- Add/view/update/delete/toggle operations
- Error handling (invalid IDs, empty descriptions)
- Edge cases (empty list, whitespace, special characters)
- Performance (50-100 tasks)
- Usability (self-explanatory interface)

See `specs/001-phase-one-todo/tasks.md` (Tasks 034-042) for detailed test scenarios.

### Future Phases

This is Phase II of a multi-phase evolution:
- **Phase III**: Database integration (PostgreSQL)
- **Phase IV**: Web API (FastAPI)
- **Phase V**: Frontend application (Next.js)

Each phase will be fully specified, planned, and implemented following SDD principles.


### Contributing

This project follows strict Spec-Driven Development. All changes must:
1. Have an approved specification
2. Follow the technical plan
3. Maintain constitutional compliance
4. Pass all acceptance criteria

### License

MIT License - Feel free to use and modify for your projects.

### Credits

Generated with [Claude Code](https://claude.com/claude-code)

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
