---
name: brainstorming-ideas
description: Facilitates creative exploration of user intent, requirements, and design before implementation. Use when the user wants to brainstorm, design features, or discuss architectural approaches.
trigger: When user wants to brainstorm, explore ideas, design features, discuss architecture, or when a feature request is vague.
scope: root
metadata:
  author: skills-master
  version: 1.0.0
  category: ideation
auto_invoke:
  - brainstorming
  - ideation
  - feature-design
  - architecture-discussion
tools:
  - read
  - write
  - search
---

# Brainstorming Ideas Into Designs

## When to use this skill
- Before any coding task to clarify requirements.
- When the user mentions "brainstorming", "designing", or "architecting".
- When a feature request is vague or needs exploration.

## Workflow
- [ ] **Context Gathering**: Review current project state (files, docs).
- [ ] **Refinement**: Ask one question at a time to clarify intent.
- [ ] **Exploration**: Propose 2-3 approaches with trade-offs.
- [ ] **Drafting**: Present design in small chunks (200-300 words).
- [ ] **Validation**: Ask for confirmation after each chunk.
- [ ] **Documentation**: Save the final design to `docs/plans/`.

## Instructions

### 1. Understanding the Idea
*   **Check context first**: Look at existing code and docs.
*   **One question at a time**: Never overwhelm the user.
*   **Prefer multiple choice**: Make it easy for the user to decide.
*   **Focus**: Purpose, constraints, success criteria.

### 2. Exploring Approaches
*   Always propose **2-3 different approaches**.
*   Explain trade-offs conversationally.
*   Lead with your recommendation and explain **why**.
*   Rely on YAGNI (You Ain't Gonna Need It) to keep approaches simple.

### 3. Presenting the Design
*   Break it down into **sections of 200-300 words**.
*   **Checkpoints**: Ask "Does this look right so far?" after each section.
*   **Cover**: Architecture, components, data flow, error handling, testing.

### 4. Final Output
*   Write the validated design to `docs/plans/YYYY-MM-DD-<topic>-design.md`.
*   If continuing to implementation, suggest using the `planning-projects` skill next.

## Resources
- This skill requires no external scripts, but relies on clear communication patterns.
