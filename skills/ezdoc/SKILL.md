---
name: ezdoc
description: Write project docs.
disable-model-invocation: true
---

# Doc — project documentation

1. The primary rules to follow in this process are:
  *  Communicate with users in their language (if the skill has no input parameters, use the operating system’s language for a single determination)
  *  Do not create, edit, or delete project files or system files unless requested or confirmed by the user; do not execute commands that could cause damage.
2. First, check the project folder to see if there is an existing project with code to determine whether to initialize the project’s basic documentation or to update or rebuild the documentation.
3. If the project documentation needs to be initialized or rebuilt, work with the user step by step to define the project’s nature, features, and objectives. For existing projects, prioritize utilizing the existing code’s entry points, manifest files, configuration files, and core modules, and gradually gather the necessary information. (If initializing a new project, it is recommended that the user run the `/ezplan` skill after the project documentation is initialized to create an initialization plan for the project code.)
4. Create or update these files in the following order:
   - `README.md` — Project overview: purpose, goals, features, tech stack, and how to run the project.
   - `FileTree.md` — Directory structure and the purpose of each key file and folder.
   - `Standards.md` — Coding style, specifications, naming conventions, interfaces, and error handling.
  - `API.md` — Create this file only if the project exposes an API; please seek feedback before creating or updating it.
  - Link to the above files in `README.md`.