---
description: Create a detailed work item specification from a queue item.
---


<!-- Extension: aide -->
<!-- Config: .specify/extensions/aide/ -->
# Create Work Item

Create a comprehensive work item specification.

## Purpose

This is Step 5 of the AI-Driven Engineering workflow. Work items are detailed specifications that contain everything needed to implement a feature, including acceptance criteria, testing prerequisites, and validation checklists.

## User Input

$ARGUMENTS

## Instructions

### Item Selection

If `$ARGUMENTS` is provided, treat it as an item number. Look up that item in the queue files under `docs/aide/queue/` and use its description to create the work item.

If `$ARGUMENTS` is empty, automatically pick the next item:
1. Read the most recent queue file in `docs/aide/queue/` (highest numbered `queue-NNN.md`)
2. Cross-reference with existing work items in `docs/aide/items/` and status in `docs/aide/progress.md`
3. Select the first item from the queue that does **not** already have a corresponding work item file in `docs/aide/items/`. A ✅ or 🚧 mark in progress.md alone is NOT sufficient to skip an item — the work item file must also exist. If progress.md shows ✅ but no work item file exists, flag this to the user as a potential inconsistency before proceeding.
4. Tell the user which item was auto-selected before proceeding

### Work Item Creation

Create a comprehensive work item specification for the selected item and save it to `docs/aide/items/NNN-descriptive-name.md`.

### Required Sections

The work item MUST include:

#### 1. Standard Sections
- Description
- Acceptance criteria
- Implementation steps
- Testing strategy
- Dependencies

#### 2. Decision Log
Add a "Decisions & Trade-offs" section where implementation decisions will be documented as work progresses. Initialize with "To be updated during implementation."

#### 3. Completion Reminder
Note that `docs/aide/progress.md` MUST be updated (📋 → 🚧 → ✅) when the item is completed.

#### 4. Project-Specific Adaptations
If this project has unique needs (e.g., specific test strategy, deployment process), adapt the template accordingly. Document any template changes in the work item.

#### 5. Verification

**Before writing this section, read `docs/aide/vision.md` to determine the project's testing philosophy.** Scale the verification section to match:

- **If the vision specifies minimal/lean testing (e.g., MVP, prototype):** Include only a short "Verification" section with the minimum steps to confirm the feature works (e.g., build succeeds, app starts, key endpoint responds). Do NOT include detailed checklists, validation templates, expected outcomes tables, or service startup guides unless the item genuinely requires external services that are non-obvious to set up.

- **If the vision specifies comprehensive testing:** Include the full testing documentation:
  - Required Services (name, version, Docker command, port)
  - Environment Configuration (env vars, secrets, config files)
  - Manual Validation Checklist
  - Expected Outcomes
  - Validation Documentation Template

**Default to minimal.** Only expand when the vision explicitly calls for thorough testing or the feature involves complex multi-service orchestration that would be unclear without documentation.

#### 6. Project-Specific Sections (Add as needed)

### Output

Save the work item to `docs/aide/items/NNN-descriptive-name.md`.

## Next Step

Start a **new chat session** and run `/speckit.aide.execute-item` with the item number to implement it.