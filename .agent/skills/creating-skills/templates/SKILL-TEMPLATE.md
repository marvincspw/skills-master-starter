---
name: <skill-name-in-gerund-format>
description: <Third-person description. What it does and when to use it. Max 1024 chars. Example: "Extracts data from PDFs. Use when user mentions document processing.">
trigger: <Specific phrase or context that activates this skill.>
scope: root
metadata:
  author: skills-master
  version: 1.0.0
  category: <ideation | design | workflow | patterns | deployment | testing | data-extraction | meta | communication>
auto_invoke:
  - <keyword-1>
  - <keyword-2>
  - <keyword-3>
tools:
  - read
  - write
  # Add as needed: bash, run_command, view_file, write_to_file, search
---

# <Skill Title — Human Readable>

## When to use this skill

- <Trigger condition 1>
- <Trigger condition 2>
- <Trigger condition 3>

## Workflow

- [ ] **<Step 1>**: <What happens in this step>
- [ ] **<Step 2>**: <What happens in this step>
- [ ] **<Step 3>**: <What happens in this step>
- [ ] **<Step 4>**: <What happens in this step>

## Instructions

### 1. <First Major Section Title>

- <Specific instruction or rule>
- <Specific instruction or rule>

```bash
# Low-freedom operation: use exact commands
<exact command here>
```

### 2. <Second Major Section Title>

```typescript
// Medium-freedom template: fill in the blanks
<code template here>
```

### 3. Output & Deliverables

- **File:** `<path/to/output/file.md>`
- **Format:** <Markdown | JSON | TypeScript | bash>
- **Contents:** <What should be in the output>

## Resources

- [<Resource Name>](<path/to/resource/or/url>) — <When to consult this>

<!--
=== PRE-PUBLISH CHECKLIST (delete this block before committing) ===
- [ ] Skill name is in gerund format (e.g., managing-, creating-, generating-)
- [ ] Description is 3rd person and includes a clear "Use when..." clause
- [ ] All YAML frontmatter fields are filled (no angle-bracket placeholders)
- [ ] SKILL.md is under 500 lines — move extra content to resources/
- [ ] All files referenced in "Resources" section actually exist
- [ ] Workflow checklist has between 3 and 7 steps
- [ ] Ran: git add . && git commit -m "feat(skills): add <skill-name>"
-->
