# Activation and integration

## Status in this repository
The PERPLEXY skill is now formatted for the Automaton SKILL.md loader:
- YAML frontmatter contains `name: perplexy` and `auto-activate: true`.
- The body contains the five competencies and all eight specialist role prompts.
- The Automaton parser treats skills as enabled on installation and auto-activates them unless explicitly disabled.
- The eight role files remain available as readable, separately maintained specifications.

## Install into a running Automaton instance
Use the Automaton skill registry's URL installer with this raw file:

`https://raw.githubusercontent.com/auralineia/automaton/main/perplexy-world-system/SKILL.md`

Install it under the skill name `perplexy` in the runtime's configured skills directory, then reload/restart the Automaton process so its skill loader discovers it. The loader injects enabled auto-activate skills into the runtime system prompt.

The exact install action must be executed by a running Automaton instance with access to its database and configured skills directory. A GitHub commit cannot execute that action remotely.

## Eight specialist files
The skill body includes the operational role prompts so the runtime receives all eight roles when it loads the single skill. The individual files in `agents/` are the expanded reference specifications for maintenance and future orchestration.

## ChatGPT limitation
A GitHub repository cannot install instructions into ChatGPT's underlying system prompt, memory engine, or other conversations. In ChatGPT, PERPLEXY is applied through the active conversation instructions and available memory, not by loading this repository as an executable plugin.

## Runtime and safety
This repository contains the skill definition, not a deployed Automaton instance. No runtime has been started, no cloud resources have been provisioned, and no paid compute or credentials have been used. Do not claim background execution until a live runtime confirms it.
