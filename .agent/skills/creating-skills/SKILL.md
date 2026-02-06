---
name: creating-skills
description: Generates high-quality, predictable, and efficient .agent/skills/ directories based on user requirements. Use when the user wants to create a new skill or automate a specific workflow within the agent environment.
trigger: When user wants to create a new skill, formalize a repetitive task, or build a skill for any task.
scope: root
metadata:
  author: skills-master
  version: 1.0.0
  category: meta
auto_invoke:
  - skill-creation
  - workflow-automation
  - skill-template
tools:
  - read
  - write
---

# Antigravity Skill Creator

## When to use this skill
- When you need to create a new skill in the `.agent/skills/` directory.
- When you want to formalize a repetitive task into a reusable skill.
- When the user asks to "build a skill for [task]".

## Workflow
- [ ] Understand the user's requirements for the new skill.
- [ ] Define the skill name (gerund-format, lowercase, hyphens).
- [ ] Draft the YAML frontmatter (name and 3rd-person description).
- [ ] Create the folder hierarchy: `.agent/skills/<skill-name>/`.
- [ ] Write the `SKILL.md` following the "Claude Way" (concise, progressive disclosure).
- [ ] Add `scripts/`, `examples/`, or `resources/` if the task is complex.
- [ ] Validate the skill by reviewing it against the "Core Structural Requirements".

## Instructions
### 1. Core Structural Requirements
Every skill you generate must follow this folder hierarchy:
- `<skill-name>/`
    - `SKILL.md` (Required: Main logic and instructions)
    - `scripts/` (Optional: Helper scripts)
    - `examples/` (Optional: Reference implementations)
    - `resources/` (Optional: Templates or assets)

### 2. YAML Frontmatter Standards
The `SKILL.md` must start with YAML frontmatter following these strict rules:
- **name**: Gerund form (e.g., `testing-code`, `managing-databases`). Max 64 chars. Lowercase, numbers, and hyphens only. No "claude" or "anthropic" in the name.
- **description**: Written in **third person**. Must include specific triggers/keywords. Max 1024 chars. (e.g., "Extracts text from PDFs. Use when the user mentions document processing or PDF files.")

### 3. Writing Principles (The "Claude Way")
* **Conciseness**: Assume the agent is smart. Do not explain basics. Focus only on unique logic.
* **Progressive Disclosure**: Keep `SKILL.md` under 500 lines. Link to secondary files if needed.
* **Forward Slashes**: Always use `/` for paths.
* **Degrees of Freedom**: 
    - Use **Bullet Points** for high-freedom tasks.
    - Use **Code Blocks** for medium-freedom templates.
    - Use **Specific Bash Commands** for low-freedom operations.

### 4. Workflow & Feedback Loops
Include:
1. **Checklists**: Markdown checklists for tracking state.
2. **Validation Loops**: "Plan-Validate-Execute" pattern.
3. **Error Handling**: Instructions for scripts should be "black boxes" (use `--help`).

## Resources
- [Skill Template](templates/SKILL-TEMPLATE.md) - Use this template for new skills
- After creating a skill, run the `skill-sync` script to update AGENTS.md files

### Post-Creation Checklist
After creating a new skill:
1. [ ] Verify SKILL.md follows the template structure
2. [ ] Ensure `scope` is correctly set (root, ui, api)
3. [ ] Run `./scripts/skill-sync.sh` to update all AGENTS.md files
4. [ ] Commit changes with: `git add . && git commit -m "feat(skills): add <skill-name>"`
5. [ ] Push to remote: `git push`
