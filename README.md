# SkillOpt Engine

A Python orchestrator that splits a coding goal into subtasks and hands them to planner, developer and reviewer agents. It calls the Gemini API and falls back to other providers when one fails.

It's an experiment, not a product. I built it to learn how multi-agent loops fail and what keeps them on track.

## What's in it

- **Model fallback:** Gemini, Mistral, Groq, OpenRouter, then a local model on Apple Silicon ([model_router.py](model_router.py)).
- **Agent roles:** planner, developer, reviewer and researcher, defined in [config/agents.yaml](config/agents.yaml).
- **Tool sandbox:** file paths are checked against the workspace, and Python runs in a separate virtual environment ([sandbox/](sandbox/)). This is not a container or a VM.
- **Human in the loop:** agents can stop and ask a person through `ask_human`.
- **Context limits:** old tool output is compacted so that long runs fit the context window ([core/compaction.py](core/compaction.py)).
- **Rules check:** goals are checked against [STRICT_RULES.md](STRICT_RULES.md) before a run.

## How a run works

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Gov as Reporails Linter
    participant Planner as Architect Agent
    participant Coder as Developer Agent (ReAct)
    participant Memory as Cognitive Memory
    participant Tools as Tool Sandbox
    participant Reviewer as Reviewer Agent

    User->>Gov: Submit Goal
    Gov->>Gov: Lint against STRICT_RULES.md (Governance)
    Gov->>Planner: Validated Goal + Memory Context
    Planner->>Coder: Delegate JSON task graph (subtasks)
    loop Each Planned Subtask
        loop ReAct Step (up to 15 iterations)
            Coder->>Tools: Emit <execute>tool(args)</execute>
            Tools->>Tools: Validate _safe_path & execute in sandbox
            Tools-->>Coder: Tool Output (Compressed)
            Coder->>Memory: Persist actionable insight
        end
        Coder->>Reviewer: Target file code & completion signal <done>
        Reviewer->>Reviewer: Deterministic AST check & semantic review
        alt APPROVE
            Reviewer->>Coder: Result (PASSED)
        else REQUEST_CHANGES
            Reviewer->>Coder: Feedback critique (Self-Healing Loop)
            Coder->>Tools: write_file patch
        end
    end
    Reviewer->>Gov: Active Evolution identifies failure pattern
    Gov->>Gov: Append new constraint to STRICT_RULES.md
```

## Tools

Agents execute actions inside the sandbox using structured `<execute>` tags:

1. **`run_python(code)`**: Write and execute raw Python scripts in the sandbox for loops, calculations, and complex logic.
2. **`run_command(cmd, is_daemon=False)`**: Run arbitrary shell commands with background daemon support.
3. **`write_file(path, content)`**: Create or overwrite files safely within workspace boundaries.
4. **`replace_file_content(path, start_line, end_line, content)`**: Surgical line-range file edits.
5. **`read_file(path)`**: Read file content with smart truncation guards.
6. **`list_dir(path)`**: List directory contents.
7. **`find_definition(symbol, file_path=None)`**: Jump to symbol definitions via Tree-Sitter AST / LSP.
8. **`find_references(symbol, file_path=None)`**: Locate all callers and references across the project.
9. **`document_symbols(path)`**: Generate AST outlines of classes, functions, and methods.
10. **`hover(symbol, file_path=None)`**: View type signatures, docstrings, and locations.
11. **`delegate_task(role, task)`**: Delegate sub-tasks to specialized sub-agents.
12. **`ask_human(question)`**: Request human feedback or clarification with fallback for non-interactive modes.
13. **`update_plan(new_tasks)`**: Dynamically adjust remaining tasks in the execution plan.
14. **`manage_task(action, task_id)`**: Inspect or terminate background daemon tasks.

---

## Try it

You need Python 3.11 or later. A Mac with Apple Silicon is only needed for the local model.

```bash
git clone https://github.com/adarrshpaul/skillopt-engine.git
cd skillopt-engine
python3 -m venv .venv && source .venv/bin/activate
pip install pytest psutil anyio python-dotenv faiss-cpu sentence-transformers pyyaml
```

Set the keys for the providers you use as environment variables: `GOOGLE_API_KEY`, `MISTRAL_API_KEY`, `GROQ_API_KEY` or `OPENROUTER_API_KEY`. Then give it a goal:

```bash
python3 -u orchestrator.py "Create a to-do API with FastAPI and a pytest suite."
```

The agents write files and run commands, so use a folder you can throw away.

## Tests

```bash
python3 -m pytest tests/test_rigorous_validation.py -v
```

## Known gaps

- The activation-steering server ([steer_server.py](steer_server.py)) works on local models only. The main orchestrator doesn't use it with cloud providers.
- Several scripts in this folder are separate experiments. [docs/SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md) maps them.

## License

[Apache 2.0](LICENSE)
