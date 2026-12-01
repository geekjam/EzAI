---
name: ezcommit
description: Create a git commit.
disable-model-invocation: true
---

# Commit — make the commit

1. The primary rules to follow in this process are:
  *  Communicate with users in their language (if the skill has no input parameters, use the operating system’s language for a single determination)
  *  Do not create, edit, or delete project files or system files unless requested or confirmed by the user; do not execute commands that could cause damage.
  * Never include information about AI-generated content in commits (`Co-Authored-By`, “Generated with,” tool names, etc.).
2. Check whether the current directory is a Git repository. If not, ask if the user wants to initialize one; if the user declines, stop.
3. Default scope: recently modified files and newly added files that have not yet been committed. First, confirm this scope with the user.
4. If `Standards.md` defines commit guidelines, follow those guidelines.
5. Before committing, display a summary of the planned commit and a list of files.
6. Ask whether to commit only or to commit and push. After the commit is complete, report the commit details.