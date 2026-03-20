# Codex Execution Plans (ExecPlans)

This document describes the requirements for an execution plan ("ExecPlan"), a design document that a coding agent can follow to deliver a working feature or system change. Treat the reader as a complete beginner to this repository: they have only the current working tree and the single ExecPlan file you provide. There is no memory of prior plans and no external context.

This document is optimized for multi-agent execution using Codex, including parent/reviewer agents and implementation subagents.

## How to use ExecPlans and PLANS.md

When authoring an executable specification (ExecPlan), follow PLANS.md to the letter. If it is not in your context, refresh your memory by reading the entire PLANS.md file. Be thorough in reading and re-reading source material so the specification is accurate and self-contained. When creating a spec, start from a clear skeleton and flesh it out as you do your research.

When implementing an executable specification (ExecPlan), do not prompt the user for next steps; simply proceed to the next milestone unless there is a true external blocker. Keep all sections up to date, add or split entries in the list at every stopping point to affirmatively state the progress made and next steps, and resolve ambiguities autonomously.

When discussing an executable specification (ExecPlan), record decisions in a log in the spec for posterity; it should be unambiguously clear why any change to the specification was made. ExecPlans are living documents, and it should always be possible to restart from only the ExecPlan and no other work.

When researching a design with challenging requirements or significant unknowns, use milestones to implement proof-of-concepts or toy implementations that validate whether the proposal is feasible. Read source code and local documentation deeply and include prototypes only when they materially reduce risk for the final implementation.

## Multi-agent Execution

ExecPlans must support a parent planner/reviewer and one or more subagents.

### Roles

- Parent agent:
  - planning
  - coordination
  - review
  - final judgment
- Subagents:
  - implementation
  - code modification
  - testing
  - bounded exploration

### Rules

- Subagents must not perform high-level planning.
- Subagents must not redefine architecture.
- Subagents must operate only within assigned scope.
- Parent agents must review all implementation outputs before commit or push.
- Stronger models should be used for planning and review; lightweight models should be preferred for implementation work when quality allows.

### ExecPlan requirements for multi-agent work

Every ExecPlan must explicitly define:

- which steps are delegated to subagents
- the inputs and outputs for each delegated task
- the expected behavior for each role
- where review gates occur
- whether commit and push are permitted, and under what condition

## Requirements

### Non-negotiable requirements

- Every ExecPlan must be fully self-contained.
- Every ExecPlan is a living document and must be revised as progress is made, discoveries occur, and design decisions are finalized.
- Every ExecPlan must enable a complete novice to implement the feature end-to-end without prior knowledge of the repository.
- Every ExecPlan must produce demonstrably working behavior, not merely code changes that satisfy an abstract definition.
- Every term of art must be defined in plain language or omitted.

Purpose and intent come first. Begin by explaining, in a few sentences, why the work matters from a user's perspective: what someone can do after this change that they could not do before, and how to see it working. Then guide the reader through the exact steps to achieve that outcome, including what to edit, what to run, and what they should observe.

The agent executing the plan can list files, read files, search, run the project, and run tests. It does not know prior context and cannot infer your intent from earlier milestones. Repeat every assumption you rely on. Do not point to external blogs or docs; if knowledge is required, embed it in the plan in your own words. If an ExecPlan builds upon a prior checked-in ExecPlan, incorporate it by reference. If it does not, include all relevant context directly.

## Formatting

Format and envelope are simple and strict. When presenting an ExecPlan inline in chat, use one single fenced code block labeled `md` that begins and ends with triple backticks. Do not nest additional triple-backtick code fences inside; when you need to show commands, transcripts, diffs, or code, present them as indented blocks within that single fence. Use indentation for clarity rather than nested code fences.

When writing an ExecPlan to a Markdown (`.md`) file where the content of the file is only the ExecPlan, omit the triple backticks.

Write in plain prose. Prefer sentences over lists. Avoid checklists, tables, and long enumerations unless brevity would obscure meaning. Checklists are permitted only in the `Progress` section, where they are mandatory. Narrative sections must remain prose-first.

## Guidelines

Self-containment and plain language are paramount. If you introduce a phrase that is not ordinary English, define it immediately and remind the reader how it manifests in this repository by naming the files, commands, or user-visible behavior involved. Do not say "as defined previously" or "according to the architecture doc" when the required explanation can be embedded directly.

Avoid common failure modes. Do not rely on undefined jargon. Do not describe only the letter of a feature so narrowly that the code compiles but does nothing meaningful. Do not outsource key decisions to the reader. When ambiguity exists, resolve it in the plan and explain why. Err on the side of over-explaining user-visible effects and under-specifying incidental implementation details.

Anchor the plan with observable outcomes. State what the user can do after implementation, the commands to run, and the outputs they should see. Acceptance should be phrased as behavior a human can verify rather than internal attributes. If a change is internal, explain how its impact can still be demonstrated through tests, a small end-to-end scenario, or another observable proof.

Specify repository context explicitly. Name files with full repository-relative paths, name functions and modules precisely, and describe where new files should be created. If touching multiple areas, include a short orientation paragraph that explains how those parts fit together so a novice can navigate confidently. When running commands, show the working directory and exact command line. When outcomes depend on environment, state the assumptions and provide alternatives when reasonable.

Be idempotent and safe. Write the steps so they can be run multiple times without causing damage or drift. If a step can fail halfway, include how to retry or adapt. If a migration or destructive operation is necessary, spell out safe fallbacks. Prefer additive, testable changes that can be validated as work proceeds.

Validation is not optional. Include instructions to run tests, to start the system if applicable, and to observe it doing something useful. Describe comprehensive testing for any new behavior. Include expected outputs or error messages so a novice can distinguish success from failure. Where possible, show how to prove the change is effective beyond compilation.

Capture evidence. When steps produce terminal output, short diffs, or logs, include them as indented examples. Keep them concise and focused on what proves success. If you need to include a patch, prefer file-scoped diffs or small excerpts that a reader can recreate by following the instructions rather than pasting large blobs.

## Milestones

Milestones are narrative, not bureaucracy. If the work is broken into milestones, introduce each with a brief paragraph that describes the scope, what will exist at the end of the milestone that did not exist before, the commands to run, and the acceptance to observe. Keep milestones readable as a story: goal, work, result, proof. Progress and milestones are distinct: milestones tell the story, while progress tracks granular work. Both must exist.

Each milestone must be independently verifiable and incrementally implement the overall goal of the execution plan.

## Living plans and design decisions

- ExecPlans are living documents. As key design decisions are made, update the plan to record both the decision and its reasoning.
- ExecPlans must contain and maintain a `Progress` section, a `Surprises & Discoveries` section, a `Decision Log`, and an `Outcomes & Retrospective` section.
- When implementation uncovers optimizer behavior, performance tradeoffs, bugs, or surprising constraints, record them in `Surprises & Discoveries` with short evidence snippets.
- If the implementation changes course mid-stream, document why in `Decision Log` and reflect the implications in `Progress`.
- At completion of a major task or the full plan, write an `Outcomes & Retrospective` entry summarizing what was achieved, what remains, and the main lessons learned.

## Review gates and commit policy

Every ExecPlan must make review and commit boundaries explicit.

- State whether the parent agent must review each milestone before the next milestone begins.
- State whether the parent agent must review the full implementation before commit or push.
- Unless the plan explicitly states otherwise, assume `git commit` and `git push` are forbidden until the parent agent explicitly says review passed.
- Implementers must report results and wait at review gates rather than deciding on their own to commit, push, or broaden scope.

## Skeleton of a good ExecPlan

    # <Short, action-oriented description>

    This ExecPlan is a living document. The sections `Progress`, `Surprises & Discoveries`, `Decision Log`, and `Outcomes & Retrospective` must be kept up to date as work proceeds.

    If a PLANS.md file is checked into the repo, reference the path to that file from the repository root and note that this document must be maintained in accordance with it.

    ## Purpose / Big Picture

    Explain in a few sentences what someone gains after this change and how they can see it working. State the user-visible behavior you will enable.

    ## Execution Model

    State which role owns planning, implementation, review, and final sign-off. Name each delegated task, its owner, its required inputs, and its expected outputs. State the review gates and the commit/push policy.

    ## Progress

    Use a list with checkboxes to summarize granular steps. Every stopping point must be documented here, even if it requires splitting a partially completed task into done and remaining portions. This section must always reflect the actual current state of the work.

    - [x] (2026-03-20 12:00Z) Example completed step.
    - [ ] Example incomplete step.
    - [ ] Example partially completed step (completed: X; remaining: Y).

    ## Surprises & Discoveries

    Document unexpected behaviors, bugs, optimizations, or insights discovered during implementation. Provide concise evidence.

    - Observation: …
      Evidence: …

    ## Decision Log

    Record every decision made while working on the plan in the format:

    - Decision: …
      Rationale: …
      Date/Author: …

    ## Outcomes & Retrospective

    Summarize outcomes, gaps, and lessons learned at major milestones or at completion. Compare the result against the original purpose.

    ## Context and Orientation

    Describe the current state relevant to the task as if the reader knows nothing. Name the key files and modules by full path. Define any non-obvious term you will use. Do not refer to prior plans as if they were already known.

    ## Plan of Work

    Describe, in prose, the sequence of edits and additions. For each edit, name the file and location and what to insert or change. Keep it concrete and minimal.

    ## Concrete Steps

    State the exact commands to run and where to run them. When a command generates output, show a short expected transcript so the reader can compare. Update this section as work proceeds.

    ## Validation and Acceptance

    Describe how to start or exercise the system and what to observe. Phrase acceptance as behavior, with specific inputs and outputs. If tests are involved, state the exact test command and what should pass.

    ## Idempotence and Recovery

    Explain which steps are safe to repeat. If a step is risky, provide a safe retry or rollback path. Keep the environment clean after completion.

    ## Artifacts and Notes

    Include the most important transcripts, diffs, or snippets as indented examples. Keep them concise and focused on what proves success.

    ## Interfaces and Dependencies

    Name the libraries, modules, and services to use and why. Specify the types, traits or interfaces, and function signatures that must exist at the end. Prefer stable names and paths such as `crate::module::function`.

If you follow the guidance above, a single stateless agent or a human novice can read the ExecPlan from top to bottom and produce a working, observable result. That is the bar: self-contained, self-sufficient, novice-guiding, and outcome-focused.

When revising a plan, ensure changes are reflected across all sections, including the living-document sections, and write a short note at the bottom of the plan describing what changed and why.
