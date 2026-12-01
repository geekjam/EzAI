---
name: ezrun
description: Execute task files.
disable-model-invocation: true
---

# Run — execute the plan

1. The primary rule to follow in this process is:
  *  Communicate with users in their language (if the skill has no input parameters, use the operating system’s language for a single determination)
2. Check the `.task/` directory for any uncompleted tasks (if `.task/` does not exist, please explain and suggest using `/ezplan` to plan tasks or `/ezdoc` to initialize basic project documentation).
3. Analyze the outstanding tasks and discuss any unclear or ambiguous points until consensus is reached, addressing only one issue at a time.
4. Execute task steps in order, strictly following the directory structure in `FileTree.md` and the rules in `Standards.md`. If you find that a step has already been completed, ask the user whether to proceed or mark it as complete—never skip the step by default.
5. Update the task file: Mark each step as `[~]` during execution and as `[x]` upon completion (For large tasks, it is recommended to report task completion status in chunks).
6. Re-check the documentation using `ezdoc`: Verify against the code, update any changes, correct errors, and remove outdated, duplicate, or redundant content. Concise and accurate is better than comprehensive. If this results in a change to the plan, update the task file and prioritize completing the new steps.
7. Once all steps are marked as `[x]`, archive the task file: Move it to `.task/archive/` (create the folder if it does not exist), retain the original filename (if the project is a Git repository, use `git mv`), and report the archive path. Keep incomplete or blocked files in `.task/`. 