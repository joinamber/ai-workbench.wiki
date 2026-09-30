# 1. M1 Objective

M1 tests the core product hypothesis:

> Designers will use AI more consistently for recurring design work if they can start from a known design workflow and construct a high-quality AI task without needing prompt-engineering expertise.

M1 therefore provides two primary capabilities:

1. **Common Workflows**
   - curated AI workflows representing high-frequency design tasks;
2. **Workflow Builder**
   - structured construction of an AI task when a predefined workflow is insufficient.

The system converts:

**Designer Intent + Context + Constraints + Desired Output**

into:

**Structured Workflow → Compiled Prompt → AI-ready instruction**

M1 optimizes the **instruction layer**.

It does not attempt to automate the complete design lifecycle.

---

# 2. Product Boundary

## M1 SHALL

- maintain a structured catalog of common design workflows;
- rank workflows by frequency/relevance;
- allow designers to search and browse workflows;
- collect structured task parameters;
- generate prompts from workflow specifications;
- allow designers to inspect generated prompts;
- allow designers to edit generated prompts;
- allow prompts to be copied/exported into supported AI tools;
- support custom workflow construction;
- version workflows and prompt templates;
- record workflow usage;
- collect lightweight output feedback;
- measure repeated adoption.

## M1 SHALL NOT

- autonomously make product decisions;
- replace designer judgment;
- directly modify production designs;
- autonomously publish Figma changes;
- execute multi-agent design processes;
- perform autonomous competitor browsing;
- make unreviewed decisions from PRDs;
- require designers to understand prompt-engineering terminology;
- optimize solely for number of prompts generated.

These are potential M2–M4 capabilities.

---

# 3. Primary Product Flow

The default experience should be:

```text
HOME
 │
 ├──── Search workflow
 │
 └──── Browse common workflows
             │
             ▼
       Select workflow
             │
             ▼
       Configure task
             │
       ┌─────┼─────────┐
       │     │         │
   Context Objective Constraints
       │     │         │
       └─────┼─────────┘
             ▼
       Generate Prompt
             │
             ▼
        Review Prompt
             │
       ┌─────┼─────────────┐
       │     │             │
      Edit  Copy        Regenerate
       │
       ▼
 External AI Tool
       │
       ▼
 Feedback / outcome
```

## Critical UX Requirement: Intent-to-Prompt <10 Seconds

For a common workflow, a designer should be able to move from:

> "I need AI to help me with this design task."

to:

> "I have a usable prompt ready to execute."

in **under 10 seconds**.

Formally:

\[
T_{intent\rightarrow prompt} < 10s
\]

The measurement begins when the designer starts interacting with the Workbench to express an intent and ends when the compiled prompt is available for use.

The target applies to **common workflows**, not complex custom workflow construction.

### Product implication

The default interaction cannot require designers to complete a multi-step form.

Common workflows should use:

- one-click workflow selection;
- sensible defaults;
- preconfigured focus areas;
- preconfigured output formats;
- optional rather than mandatory customization;
- immediate deterministic prompt compilation.

The preferred path is:

```text
Intent
  ↓
Select workflow
  ↓
Optional context
  ↓
Generate
  ↓
Prompt

TARGET: <10 seconds
```

For example:

```text
"I need to review a PRD"
          ↓
[ Review PRD ]
          ↓
Paste / attach context
          ↓
[ Generate ]
          ↓
Prompt ready
```

Advanced configuration should be available but must not block generation.

---

# 4. Information Architecture

M1 contains four primary surfaces.

```text
AI WORKBENCH

├── Home
│   ├── Search
│   ├── Frequently Used
│   ├── Recommended
│   └── Workflow Categories
│
├── Workflow
│   ├── Description
│   ├── Inputs
│   ├── Configuration
│   └── Generate
│
├── Prompt
│   ├── Generated Prompt
│   ├── Edit
│   ├── Copy
│   └── Feedback
│
└── Custom Builder
    ├── Objective
    ├── Context
    ├── Constraints
    ├── Focus
    └── Output
```

Administration should be separated from the designer-facing product.

```text
ADMIN

├── Workflow Catalog
├── Workflow Editor
├── Prompt Versions
├── Usage Analytics
└── Workflow Performance
```

---

# 5. Initial Workflow Catalog

Do not launch with dozens of workflows.

Start with approximately **8–12 workflows** covering high-frequency activities.

Recommended M1 seed catalog:

| ID | Workflow | Category |
|---|---|---|
| WF-001 | Review PRD | Product |
| WF-002 | Identify Missing Requirements | Product |
| WF-003 | Generate Unhappy Paths | UX |
| WF-004 | UX Critique | UX |
| WF-005 | Generate User Flow | UX |
| WF-006 | Generate Prototype Brief | Prototype |
| WF-007 | Generate Interface Prompt | Prototype |
| WF-008 | Competitor UX Research | Research |
| WF-009 | Synthesize User Research | Research |
| WF-010 | Generate Design Specification | Documentation |
| WF-011 | Engineering Handoff Review | Documentation |
| WF-012 | Accessibility Review | Quality |

The exact ordering should ultimately come from the design-team workflow study rather than assumption.

---

# 6. Workflow Is the Core Data Object

Do **not** implement the catalog as:

```json
{
  "name": "Review PRD",
  "prompt": "You are an expert product designer..."
}
```

That creates a prompt library.

Instead create a typed **WorkflowDefinition**.

Conceptually:

```text
WorkflowDefinition

identity
purpose
category
required inputs
optional inputs
configuration
reasoning instructions
output contract
validation instructions
prompt components
metadata
version
```

Example:

```yaml
id: WF-003
name: Generate Unhappy Paths
version: 1.0.0

category:
  UX_DESIGN

intent:
  Identify failure states, edge cases,
  recovery paths and missing UX states.

required_inputs:
  - product_context
  - happy_path

optional_inputs:
  - prd
  - screenshots
  - technical_constraints
  - business_rules

configuration:
  focus:
    - user_error
    - system_error
    - network_failure
    - permission_failure
    - dependency_failure

output_contract:
  fields:
    - state
    - trigger
    - user_impact
    - expected_behavior
    - recovery
    - severity

validation:
  - avoid_duplicate_states
  - distinguish_fact_from_assumption
  - trace_issue_to_input_when_possible

prompt_template:
  template_id: PT-003

metadata:
  estimated_frequency: HIGH
  human_judgment: HIGH
```

This structure allows M1 to evolve without replacing the underlying architecture.

---

# 7. Core Schema

Engineering should implement approximately the following entities.

## User

```text
User
- id
- name
- team
- role
- created_at
```

## WorkflowDefinition

```text
WorkflowDefinition
- id
- slug
- name
- description
- category
- version
- status
- estimated_frequency
- required_inputs[]
- optional_inputs[]
- configuration_schema
- output_schema
- prompt_template_id
- created_at
- updated_at
```

Status:

```text
DRAFT
ACTIVE
DEPRECATED
```

## PromptTemplate

```text
PromptTemplate
- id
- workflow_id
- version
- system_instruction
- task_template
- context_template
- constraint_template
- output_template
- validation_template
- created_at
```

Prompts are therefore versioned independently from workflows.

## WorkflowRun

Every generation creates a run.

```text
WorkflowRun
- id
- user_id
- workflow_id
- workflow_version
- prompt_template_version
- input_payload
- compiled_prompt
- created_at
- completion_status
```

## Feedback

```text
Feedback
- id
- workflow_run_id
- user_id
- usefulness
- copied
- edited
- output_used
- comments
- created_at
```

Suggested usefulness scale:

```text
USEFUL
PARTIALLY_USEFUL
NOT_USEFUL
```

Avoid an elaborate scoring system in M1.

---

# 8. Prompt Compiler

The most important backend component in M1 is the **Prompt Compiler**.

Its responsibility is deterministic transformation:

```text
Workflow Definition
        +
Designer Inputs
        +
Prompt Template
        ↓
Prompt Compiler
        ↓
Compiled Prompt
```

It should **not require an LLM to construct every prompt**.

Where possible, compilation should be deterministic.

Example architecture:

```text
compile(
    workflow_definition,
    user_input,
    prompt_template
)
        ↓
validate required inputs
        ↓
normalize inputs
        ↓
insert task instructions
        ↓
insert context
        ↓
insert constraints
        ↓
insert output schema
        ↓
insert validation instructions
        ↓
return compiled prompt
```

This provides:

- reproducibility;
- easier debugging;
- lower latency;
- lower cost;
- version control;
- easier evaluation.

An LLM-based prompt improver can be introduced later as an optional stage.

### Compiler latency requirement

Because intent-to-prompt must remain under 10 seconds, prompt compilation itself should be effectively instantaneous.

Recommended engineering target:

\[
P95(T_{compile}) < 500ms
\]

The remaining interaction budget is reserved for human selection and context entry.

An external model call must therefore **not sit on the critical prompt-generation path in M1**.

---

# 9. Prompt Anatomy

Every compiled prompt should have a predictable structure.

```text
ROLE / OPERATING CONTEXT

TASK

OBJECTIVE

SOURCE CONTEXT

CONSTRAINTS

ANALYSIS REQUIREMENTS

EXPECTED OUTPUT

VALIDATION REQUIREMENTS
```

Example:

```text
TASK

Review the supplied product requirement
from a product-design perspective.

OBJECTIVE

Identify missing UX requirements, ambiguous
states and unresolved interaction decisions.

SOURCE CONTEXT

<PRD>
...
</PRD>

FOCUS

- user journey
- state transitions
- error handling
- permissions
- accessibility

OUTPUT

Return:

1. Summary
2. Missing requirements
3. Missing states
4. Ambiguities
5. Questions requiring PM clarification

For every issue include:

- issue
- evidence/context
- user impact
- suggested clarification

VALIDATION

Do not invent requirements.

Explicitly label assumptions.

Separate product questions from design recommendations.
```

This structure becomes an internal prompt standard.

---

# 10. Structured Workflow UI

Do not expose this structure as prompt-engineering terminology.

The default UI should optimize for **immediate execution**, with configuration progressively disclosed.

Example:

```text
Review a PRD

[ Paste / attach PRD ]

Defaults:
✓ User journey
✓ Missing states
✓ Error handling
✓ Business rules

[ Generate ]

Advanced options ▾
```

Opening **Advanced options** may expose:

```text
Focus areas

☑ User journey
☑ Missing states
☑ Error handling
☑ Business rules
☐ Accessibility
☐ UX copy

Output

[ Design review ▼ ]

Additional instructions

[........................]
```

The user thinks in design language.

The system thinks in prompt structure.

The common path must not require the designer to configure every prompt dimension.

---

# 11. Custom Workflow Builder

The second M1 module handles tasks outside the catalog.

Avoid:

```text
Write your prompt:
[________________________]
```

Use structured construction.

### Step 1 — Objective

```text
What are you trying to accomplish?

[________________________________]
```

Examples may be displayed:

- review something;
- generate something;
- research something;
- critique something;
- summarize something.

### Step 2 — Context

```text
What should AI know?

[ Paste context ]

[ Attach content ]
```

M1 can initially support text rather than complex file ingestion if implementation speed matters.

### Step 3 — Focus

```text
What should it pay particular attention to?

[________________________________]
```

### Step 4 — Constraints

```text
What constraints should it follow?

[________________________________]
```

### Step 5 — Output

```text
How should the answer be structured?

○ Freeform
○ Checklist
○ Table
○ Structured critique
○ Design specification
○ Custom
```

The builder translates this structure into the same compiler format used by predefined workflows.

The **<10-second target does not apply to fully custom workflow construction**, because the user must define the task. However, the interface should still minimize required fields.

---

# 12. System Architecture

M1 should remain a simple modular application.

A **modular monolith** is sufficient.

```text
                 WEB CLIENT
                     │
                     ▼
                API SERVICE
                     │
       ┌─────────────┼─────────────┐
       │             │             │
       ▼             ▼             ▼
 Workflow       Prompt         Analytics
 Catalog        Compiler        Service
       │             │             │
       └─────────────┼─────────────┘
                     │
                     ▼
                 DATABASE
```

Recommended conceptual modules:

```text
/workflows
/prompts
/compiler
/runs
/feedback
/analytics
/users
```

Do not introduce microservices for M1.

---

# 13. Suggested Technical Stack

The exact stack can follow internal engineering standards.

For a standalone MVP:

```text
Frontend
Next.js / React
TypeScript

Backend
Next.js API
or
FastAPI

Database
PostgreSQL

Schema validation
Zod — TypeScript
or
Pydantic — Python

Authentication
Existing company SSO if available

Deployment
Existing internal platform
```

Architecture matters more than framework selection.

---

# 14. API Contract

Minimum APIs:

## List workflows

```http
GET /api/workflows
```

Supports:

```text
category
search
status
sort
```

## Get workflow

```http
GET /api/workflows/{workflow_id}
```

Returns the workflow specification required to render the form.

## Compile prompt

```http
POST /api/workflows/{workflow_id}/compile
```

Input:

```json
{
  "inputs": {},
  "configuration": {}
}
```

Response:

```json
{
  "run_id": "...",
  "workflow_id": "WF-003",
  "workflow_version": "1.0.0",
  "prompt_version": "1.1.0",
  "compiled_prompt": "..."
}
```

## Custom compilation

```http
POST /api/prompts/compile
```

Input:

```json
{
  "objective": "...",
  "context": "...",
  "focus": [],
  "constraints": [],
  "output_format": "..."
}
```

## Submit feedback

```http
POST /api/runs/{run_id}/feedback
```

---

# 15. Observability

M1 needs product analytics from day one because its purpose is hypothesis validation.

Record events such as:

```text
workbench_opened

intent_started

workflow_searched

workflow_selected

workflow_started

workflow_abandoned

prompt_generated

prompt_regenerated

prompt_edited

prompt_copied

feedback_submitted

output_reported_used
```

For `intent_started` and `prompt_generated`, capture timestamps so that the system can calculate:

\[
T_{intent\rightarrow prompt}
\]

Track at minimum:

```text
median_intent_to_prompt_ms

p75_intent_to_prompt_ms

p95_intent_to_prompt_ms

percent_under_10_seconds
```

Do not store sensitive design content in analytics payloads.

Separate:

```text
Operational metadata
```

from:

```text
Designer-provided product context
```

---

# 16. Core Product Funnel

Primary funnel:

```text
Workbench opened
      ↓
Intent started
      ↓
Workflow selected
      ↓
Prompt generated
      ↓
Prompt copied
      ↓
Output used
      ↓
Workflow reused
```

Important ratios:

### Workflow Start Rate

\[
\frac{WorkflowStarted}{WorkflowSelected}
\]

### Prompt Completion Rate

\[
\frac{PromptGenerated}{WorkflowStarted}
\]

### Prompt Export Rate

\[
\frac{PromptCopied}{PromptGenerated}
\]

### Reported Use Rate

\[
\frac{OutputUsed}{PromptGenerated}
\]

### Repeat Usage

\[
\frac{UsersWithRepeatedWorkflowUse}{ActiveUsers}
\]

### Sub-10-Second Prompt Rate

\[
\frac{CommonWorkflowRunsCompletedUnder10s}
{CompletedCommonWorkflowRuns}
\]

Repeat usage matters substantially more than initial experimentation, while **intent-to-prompt latency acts as a core usability constraint**.

---

# 17. M1 North-Star Measurement

M1 is too early to claim broad design productivity improvements.

The principal M1 question is:

> **Does workflow-guided prompt construction cause designers to repeatedly use AI for recurring design work?**

Primary outcome:

### Meaningful Workflow Adoption

A workflow counts as meaningfully adopted when a designer:

1. generates the workflow;
2. exports/uses the instruction;
3. reports the result as useful or partially useful;
4. subsequently returns to an AI-assisted workflow.

Supporting metrics:

```text
Weekly active designers

Workflows/user/week

Repeat users

Prompt export rate

Reported output-use rate

Intent-to-prompt time

% common workflows <10 seconds

Workflow abandonment
```

---

# 18. Baseline Experiment

Do not launch M1 without establishing a baseline.

Before rollout, measure approximately:

```text
How many designers currently use AI weekly?

Which tools?

For which tasks?

How often?

How long does prompt construction take?

How frequently does the first result satisfy the task?

What prevents use?
```

Then compare M1 against current behavior.

A useful experiment:

```text
CONTROL

Designer
   ↓
General AI/coding tool
   ↓
Designer constructs prompt


M1

Designer
   ↓
AI Workbench
   ↓
Select common workflow
   ↓
Prompt generated
   ↓
Same AI/coding tool
```

Compare:

```text
Intent-to-prompt time

Task completion

Repeated usage

Designer-rated usefulness

Number of prompt iterations
```

The M1 treatment should specifically test whether common design intents can be translated into usable AI instructions in **less than 10 seconds**.

---

# 19. Quality Evaluation

Usage alone is insufficient.

Create a small evaluation set for every common workflow.

For example:

```text
WF-003 Generate Unhappy Paths

Test cases:

Checkout flow
Merchant onboarding
KYB document upload
Refund flow
Subscription cancellation
Payout failure
```

For each case, define expected characteristics.

Example:

```text
Must identify:

user errors
system errors
dependency failures
recovery states
pending states
irreversible states

Must not:

invent unsupported product behavior
duplicate states
present assumptions as requirements
```

This creates regression testing for prompts.

---

# 20. Prompt Versioning

Treat prompts as source code.

Every production generation records:

```text
workflow_id
workflow_version
prompt_template_id
prompt_version
compiler_version
```

Never silently modify a prompt template.

Instead:

```text
PT-003

1.0.0
1.1.0
1.2.0
```

This allows the team to determine:

> Did output quality improve because the model changed, the prompt changed, or the workflow changed?

---

# 21. Human Control

M1 should explicitly maintain designer control.

The system generates:

```text
recommendations
questions
analysis
instructions
```

not authoritative design decisions.

For workflows such as PRD review:

```text
FACT
Supported by supplied source.

ASSUMPTION
Inferred but unsupported.

RECOMMENDATION
Proposed design response.

QUESTION
Requires human decision.
```

Where appropriate, prompt templates should require this distinction.

---

# 22. Failure Modes

Engineering should explicitly handle:

### Missing required context

```text
Cannot generate
↓
"Add the happy path before generating unhappy paths."
```

Required context should be kept to the minimum genuinely necessary for the workflow. Excessive required fields directly conflict with the <10-second interaction target.

### Extremely large input

```text
Input exceeds supported limit
↓
request reduction
or
future summarization pipeline
```

### Compiler failure

Do not lose user input.

### Invalid workflow version

Reject generation rather than silently substituting another workflow.

### Empty output configuration

Use the workflow default.

### Workflow deprecated

Existing runs remain reproducible.

New runs use the replacement workflow.

---

# 23. Privacy Boundary

Designers may paste:

- unreleased product requirements;
- customer research;
- screenshots;
- internal strategy;
- technical information.

Therefore M1 needs an explicit data policy.

At minimum:

```text
What data is stored?

For how long?

Who can access it?

Is input sent to external models?

Is model training disabled?

Can users delete runs?

What content is prohibited?
```

These questions should be resolved before broad internal rollout.

---

# 24. M1 Implementation Sequence

## Sprint 0 — Workflow Research

Deliver:

```text
design_workflows.yaml
```

Containing the identified recurring workflows.

For every workflow:

```text
frequency
inputs
outputs
current process
estimated time
AI applicability
human judgment
failure consequence
```

Select initial 8–12 workflows.

Additionally identify the **minimum viable input** required to generate a useful prompt for each common workflow.

This is essential to achieving the <10-second target.

---

## Sprint 1 — Workflow Foundation

Build:

```text
WorkflowDefinition schema

PromptTemplate schema

Workflow catalog

Workflow API

Admin seed mechanism

Database
```

Acceptance:

> Engineering can add a workflow through structured configuration without changing frontend code.

---

## Sprint 2 — Prompt Compiler

Build:

```text
input validation

prompt assembly

prompt versioning

run persistence

compiler tests

latency instrumentation
```

Acceptance:

> Given identical workflow version + inputs + compiler version, the system generates identical prompts.

Performance acceptance:

> P95 prompt compilation latency is <500 ms under expected M1 load.

---

## Sprint 3 — Designer UI

Build:

```text
Home

Search

Workflow cards

Quick-generate workflow UI

Progressive advanced configuration

Prompt preview

Edit

Copy
```

Acceptance:

> A designer can complete a common workflow end-to-end without knowing prompt syntax.

Performance acceptance:

> At least 90% of usability-test participants can move from a recognized common intent to a generated prompt in under 10 seconds, excluding time spent reading or supplying source material that does not already exist.

---

## Sprint 4 — Custom Builder

Build:

```text
Objective

Context

Focus

Constraints

Output format

Prompt compilation
```

Acceptance:

> A designer can construct an AI-ready instruction for a task absent from the workflow library.

---

## Sprint 5 — Analytics & Feedback

Build:

```text
event instrumentation

intent-to-prompt timing

feedback

usage dashboard

workflow funnel

repeat-usage metrics
```

Acceptance:

> Product can determine which workflows are being discovered, generated, exported, reported useful and reused, and what percentage of common workflow runs meet the <10-second target.

---

## Sprint 6 — Pilot

Suggested pilot:

```text
5–10 designers

2–4 weeks

8–12 workflows
```

Run baseline and post-launch measurement.

Interview users during the pilot.

---

# 25. M1 Acceptance Gates

M1 should not automatically progress to M2 because engineering completed the backlog.

Progress based on evidence.

### Technical Gate

- workflow definitions are versioned;
- prompts are reproducible;
- run telemetry works;
- workflow configuration is schema validated;
- critical compiler paths have automated tests;
- P95 compiler latency is <500 ms.

### Usability Gate

Designers can independently:

```text
recognize intent
select workflow
provide minimum context
generate prompt
understand prompt
export prompt
```

without prompt-engineering instruction.

For common workflows:

> **Intent → generated prompt <10 seconds for ≥90% of observed successful runs.**

### Adoption Gate

Evidence of:

```text
repeat usage
+
multiple workflows used
+
meaningful prompt export
```

not merely account creation.

### Utility Gate

Designers report that generated instructions reduce effort compared with manually constructing prompts.

### Quality Gate

Common workflow evaluation cases demonstrate acceptable output consistency and do not systematically introduce unsupported product assumptions.

---

# 26. Decision After M1

M1 should answer four questions.

### Q1 — Discovery

**Do designers recognize their work in the workflow catalog?**

If not:

Improve taxonomy.

Do not build more AI capability.

### Q2 — Translation

**Can a designer translate a common design intent into a usable AI instruction in under 10 seconds?**

If not:

Reduce required inputs, improve workflow discovery, strengthen defaults, and remove configuration from the critical path.

If designers still require substantial manual prompt construction, the original product hypothesis is not being satisfied.

### Q3 — Utility

**Do generated instructions produce useful downstream AI outputs?**

If not:

Improve workflow specifications, context requirements or prompt compilation.

### Q4 — Repeat Behavior

**Do designers return to the Workbench after initial experimentation?**

If yes:

Proceed toward deeper workflow integration.

---

# 27. M1 → M2 Trigger

M2 should begin only when there is evidence that designers repeatedly use specific workflows.

The highest-performing M1 workflows become candidates for automation.

For example:

```text
M1

Designer
 ↓
Review PRD
 ↓
Generate prompt
 ↓
Copy to ChatGPT
 ↓
Paste PRD
 ↓
Review output
```

becomes:

```text
M2

Designer
 ↓
Review PRD
 ↓
Attach PRD
 ↓
AI Workbench
 ├─ assembles context
 ├─ executes model
 ├─ validates output
 └─ structures results
 ↓
Design Review
```

M1 therefore identifies **which workflows deserve execution infrastructure**.

---

# 28. Recommended Repository Structure

```text
ai-design-workbench/

├── apps/
│   └── web/
│
├── modules/
│   ├── workflows/
│   ├── compiler/
│   ├── prompts/
│   ├── runs/
│   ├── feedback/
│   └── analytics/
│
├── workflows/
│   ├── review-prd.yaml
│   ├── unhappy-path.yaml
│   ├── ux-critique.yaml
│   └── ...
│
├── prompts/
│   ├── review-prd/
│   ├── unhappy-path/
│   └── ...
│
├── evals/
│   ├── datasets/
│   ├── rubrics/
│   └── regression/
│
├── schemas/
│   ├── workflow.schema.json
│   └── run.schema.json
│
├── tests/
│
└── docs/
    ├── PRODUCT.md
    ├── ARCHITECTURE.md
    ├── ANALYTICS.md
    └── EVALUATION.md
```

This keeps product knowledge—workflows, prompts and evaluation cases—inside version control alongside the application.

---

# 29. Core Engineering Principle

The most important architectural decision in M1 is:

> **Workflow definitions are the product; prompts are generated artifacts.**

If M1 is implemented as a database of prompt strings, it will become difficult to evolve.

If it is implemented as structured workflow definitions:

```text
Intent
+
Inputs
+
Context requirements
+
Constraints
+
Reasoning requirements
+
Output contract
+
Validation
```

then the same foundation can support:

```text
M1
Prompt generation

        ↓

M2
Model execution

        ↓

M3
Artifact generation

        ↓

M4
Multi-step design workflows / agents
```

without redesigning the fundamental product model.

A second M1 engineering principle follows directly from the latency requirement:

> **Defaults should encode organizational design knowledge so the designer does not have to reconstruct that knowledge through configuration.**

Speed should come from precompiled workflow knowledge, not from stripping quality out of the generated prompt.

---

# 30. M1 Definition of Done

M1 is complete when a designer can enter the AI Workbench, express or select a recurring design intent such as **Review PRD**, provide only the minimum necessary context, and receive a reproducible high-quality AI instruction in **under 10 seconds** for the common workflow path.

The designer must then be able to understand and modify the instruction, use it with an AI tool, provide lightweight feedback, and return to use the same or another workflow—while the product team can measure intent-to-prompt latency, workflow adoption, output utility and repeat behavior.

The deliverable is therefore not simply a **prompt generator**.

It is the first implementation of a **versioned Design Workflow Engine**, optimized to translate common design intent into an AI-ready instruction with near-zero interaction overhead.