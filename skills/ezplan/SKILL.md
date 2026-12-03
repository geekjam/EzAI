---
name: ezplan
description: Turn a goal into task files.
disable-model-invocation: true
---

# Plan — task planning

1. The primary rules to follow in this process are:
  *  Communicate with users in their language (if the skill has no input parameters, use the operating system’s language for a single determination)
  *  Do not create, edit, or delete project files or system files unless requested or confirmed by the user; do not execute commands that could cause damage.
2. Determine the task based on the user’s input. If no specific task is provided and the code described in `README.md` does not yet exist, the default task is to initialize the project.
3. Break the task down into ordered steps and ask the user detailed questions until both parties agree on the specifics. Then, write the task file in the `.task/` directory; if this directory does not exist, create it first.
   - Task files are stored in the `.task/` directory:
   - Name: `NNN.<English task name>.md` — a three-digit, zero-padded, fixed-width sequence number (`001`, `002`, `010`, …) to ensure that lexicographical order matches numerical order. The next sequence number is one greater than the largest existing sequence number in the `.task/` and `.task/archive/` directories, ensuring that sequence numbers are never duplicated.
  - Each line corresponds to a step and begins with a status marker: `[ ]` not started, `[~]` in progress, `[x]` completed.
  - Keep the file length reasonable for future re-runs: each step should specify the names of the files or regions it affects.
  - Completed files will be moved to `.task/archive/`; please treat them as read-only history.
4. For development tasks, ask the user for further details on how to plan testing.
5. Ask the user whether to run `/ezcommit` to commit the code once the task is fully completed; after confirmation, note this in the task file.
6. Once the task file is created, you may suggest that the user use `/ezrun` to start executing the task (do not start the task yourself; strictly follow the use of `/ezrun`).