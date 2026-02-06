---
name: {{SKILL_NAME}}
description: {{DESCRIPTION}}
trigger: {{TRIGGER_CONDITIONS}}
scope: {{SCOPE}}  # Options: root, ui, api, backend, frontend
metadata:
  author: skills-master
  version: 1.0.0
  category: {{CATEGORY}}  # Options: workflow, patterns, design, data-extraction, meta, ideation
auto_invoke:
  - {{AUTO_INVOKE_1}}
  - {{AUTO_INVOKE_2}}
tools:
  - read
  - write
  # Add more as needed: bash, search, grep
---

# {{SKILL_TITLE}}

## When to use this skill
- {{TRIGGER_1}}
- {{TRIGGER_2}}
- {{TRIGGER_3}}

## Workflow
- [ ] **Step 1**: {{WORKFLOW_STEP_1}}
- [ ] **Step 2**: {{WORKFLOW_STEP_2}}
- [ ] **Step 3**: {{WORKFLOW_STEP_3}}
- [ ] **Step 4**: {{WORKFLOW_STEP_4}}

## Instructions

### 1. {{SECTION_1_TITLE}}
{{SECTION_1_CONTENT}}

### 2. {{SECTION_2_TITLE}}
{{SECTION_2_CONTENT}}

### 3. {{SECTION_3_TITLE}}
{{SECTION_3_CONTENT}}

## Resources
- [Resource 1](resources/{{RESOURCE_1}})
- [Resource 2](resources/{{RESOURCE_2}})
