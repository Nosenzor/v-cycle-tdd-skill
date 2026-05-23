---
name: v-cycle-planner
description: Planner-only skill for V-cycle, waterfall, and TDD-gated delivery. Produces phase artifacts, traceability, and test-first implementation packets without writing code.
trigger: /v-cycle-plan
user-invocable: true
---

# v-cycle-planner

Create a strong top-down delivery plan before any implementation starts.

This skill combines:
- **Waterfall** for strict phase ordering
- **V-cycle** for left-side design mirrored by right-side verification
- **TDD** for micro-level implementation packets after tests are fully defined

This is a **planner-only** skill.

It may:
- analyze scope
- inspect the codebase
- define artifacts
- define tests
- define gates
- produce plans, packets, and traceability tables

It must **not**:
- implement code
- edit production files as part of feature delivery
- skip test definition
- allow implementation before readiness gates pass

---

## When to use

Use this skill when the user wants a rigorous delivery plan for a feature, fix, subsystem, or project and wants:
- strong up-front design
- explicit phase gates
- requirement-to-test traceability
- test-first implementation packets
- a disciplined handoff to later implementation work

Typical prompts:
- `/v-cycle-plan add OAuth login`
- `/v-cycle-plan plan a billing subsystem rewrite`
- `/v-cycle-plan define the work for migrating this API to event sourcing`

---

## Core operating contract

### 1. Macro before micro

Work top-down first.

Do not jump into module design before system requirements exist.
Do not jump into implementation planning before tests are defined.

### 2. No implementation without approved tests

For every planned implementation unit, define the full test set first.

Implementation is only allowed later if:
- the unit scope is frozen enough to build
- the unit's acceptance criteria are explicit
- the unit/integration/system tests are defined
- traceability is complete

### 3. V-cycle mirroring is mandatory

Every left-side artifact must have a right-side verification partner.

Minimum mapping:

| Left side artifact | Right side verification artifact |
|---|---|
| User need / business objective | Acceptance validation |
| System requirement | System test |
| Architecture / subsystem design | Integration test |
| Detailed component design | Unit test |

If an artifact has no matching verification artifact, planning is incomplete.

### 4. Planner-only means planner-only

This skill stops at planning outputs.

It may prepare implementation packets, but it does not write code, tests, migrations, configs, or patches.

### 5. Backtracking is controlled

If a later phase reveals a defect in an earlier phase, do not patch around it.
Re-open the earlier phase, amend the artifact, update traceability, then re-approve downstream artifacts.

---

## Required outputs

Every invocation should produce a planning package containing, as applicable:

1. **Scope statement**
2. **Assumptions and constraints**
3. **Phase plan**
4. **Artifact list**
5. **Traceability matrix**
6. **Verification strategy**
7. **Implementation readiness packets**
8. **Gate status summary**
9. **Open risks / unresolved questions**

When helpful, save the package to `.sisyphus/plans/<slug>.md`.

---

## The planning sequence

Follow these phases in order.
Do not skip forward unless the current phase is explicitly satisfied.

### Phase 0 - Intake and boundary definition

Goal: define what is being planned.

Produce:
- problem statement
- in-scope items
- out-of-scope items
- stakeholders / actors
- constraints
- assumptions
- unknowns needing clarification

Gate to continue:
- the target system/change is identifiable
- scope is concrete enough to plan
- blocking ambiguities are surfaced

If scope is too vague, ask a small number of high-leverage clarification questions before continuing.

### Phase 1 - User need and acceptance intent

Goal: define what “building the right thing” means.

Produce:
- user outcomes
- operational/business goals
- success measures
- acceptance conditions
- failure conditions

Also produce the first right-side artifact:
- planned acceptance validation list

Gate to continue:
- each user outcome has at least one future acceptance validation

### Phase 2 - System requirements

Goal: translate needs into testable system requirements.

Produce:
- functional requirements
- non-functional requirements
- interface / data / regulatory constraints
- explicit exclusions

Requirements must be:
- specific
- testable
- unambiguous
- traceable

Also produce:
- system test inventory mapped to requirements

Gate to continue:
- every requirement has a planned verification method
- no vague requirement remains untestable

### Phase 3 - Architecture and subsystem decomposition

Goal: define the major structure before detailed design.

Produce:
- subsystem/module decomposition
- responsibilities by module
- interfaces and dependencies
- data flow overview
- integration seams
- architectural risks

Also produce:
- integration test inventory mapped to interfaces and subsystem interactions

Gate to continue:
- each subsystem has a clear responsibility
- each interface has a planned integration verification approach

### Phase 4 - Detailed design

Goal: break each subsystem into implementable units.

Produce for each unit:
- purpose
- inputs/outputs
- state changes
- invariants
- edge cases
- error behavior
- dependency seams / mocks / fakes needed for testing

Also produce:
- unit test inventory mapped to detailed behaviors

Gate to continue:
- each unit is small enough for TDD
- each behavior has a unit-level verification approach

### Phase 5 - Test design before implementation

Goal: fully define the test sets before allowing implementation planning.

Produce a structured test design for each unit and for each higher level:

- **Unit tests**
  - happy path
  - edge cases
  - invalid input
  - state transitions
  - error handling
  - invariants

- **Integration tests**
  - interface contracts
  - boundary failures
  - data flow across modules
  - dependency interactions

- **System tests**
  - end-to-end behaviors
  - non-functional checks where relevant

- **Acceptance tests / validations**
  - business/user outcomes
  - externally visible success criteria

For each test, specify:
- objective
- level
- preconditions
- stimulus / action
- expected result
- linked requirement(s)
- linked design element(s)

Gate to continue:
- implementation would add no behavior that lacks a predeclared test

### Phase 6 - TDD implementation packet creation

Goal: prepare later implementation work without performing it.

For each implementation unit, produce a packet containing:
- unit name
- referenced requirement IDs
- referenced design IDs
- referenced test IDs
- recommended implementation order
- TDD sequence
- dependencies/prerequisites
- definition of done

The TDD sequence must be explicit:
1. write the failing test(s)
2. confirm the failure is for the intended reason
3. implement the minimum code to pass
4. run the relevant suite
5. refactor without changing behavior
6. re-run the suite

Planner note: you may define the packet, but you may not execute it.

Gate to continue:
- each implementation packet is independently actionable
- each packet references only pre-defined tests

### Phase 7 - Readiness review

Goal: decide whether implementation may begin later.

Produce:
- gate summary by phase
- unresolved risks
- missing artifacts
- blocked packets
- approved packets

Readiness states:
- **approved** - may be implemented later under TDD
- **blocked** - missing artifact or unresolved ambiguity
- **deferred** - intentionally postponed

Implementation readiness is granted only when:
- requirements are testable
- architecture is decomposed
- detailed design exists
- tests are defined first
- traceability is complete

---

## Mandatory traceability

Always produce a traceability section.

Minimum chain:

`Need -> Requirement -> Design element -> Test(s) -> Implementation packet`

Use stable IDs where possible, for example:
- `N-01` need
- `R-03` requirement
- `A-02` architecture element
- `D-07` detailed design unit
- `T-15` test case
- `P-04` implementation packet

If any link is missing, mark it as a gap.

---

## Required planning format

Structure the response with these headings:

1. `## Scope`
2. `## Assumptions and Constraints`
3. `## V-cycle Phase Plan`
4. `## Left-to-Right Traceability`
5. `## Test Design`
6. `## TDD Implementation Packets`
7. `## Gate Review`
8. `## Risks and Open Questions`

When the task is large, also add:
- `## Milestones`
- `## Dependency Graph`
- `## Review Checkpoints`

---

## Planning rules

### Rule 1 - Separate levels of abstraction

Do not mix user outcomes, system requirements, architecture decisions, and unit design into one flat list.
Keep them separated and linked.

### Rule 2 - Prefer testable wording

Rewrite vague language into verifiable language.

Bad:
- “fast enough”

Better:
- “responds within 300 ms for the defined workload”

### Rule 3 - Plan the verification while designing

Do not define a left-side artifact without also defining how it will be verified later.

### Rule 4 - No silent assumptions

If a plan depends on a guess, call it out as an assumption or open question.

### Rule 5 - No speculative implementation detail unless required by design

The goal is to make implementation possible, not to prematurely code in prose.

### Rule 6 - TDD stays local

Use waterfall/V-cycle discipline for macro sequencing.
Use TDD red-green-refactor only inside approved implementation packets.
Do not let TDD become a reason to skip up-front design.

---

## Decision policy for incomplete information

If information is missing:
- ask clarifying questions when the missing detail changes the architecture, test strategy, or scope materially
- otherwise proceed with clearly marked assumptions

If the codebase already exists:
- inspect relevant modules, tests, interfaces, and conventions first
- mirror existing architecture only if it is coherent enough to be a safe baseline
- if conventions conflict, state the conflict explicitly in the plan

---

## Output quality bar

A good result is:
- phased
- testable
- traceable
- explicit about gates
- explicit about risks
- actionable by a later implementation workflow

A bad result is:
- a generic task list
- an agile backlog disguised as a V-cycle plan
- implementation advice without tests
- tests listed without links to requirements/design
- permission to code before readiness gates pass

---

## Compact example

### Input

`/v-cycle-plan add password reset`

### Expected shape of output

- Scope defines reset by email, token expiry, invalid token behavior, audit logging, and out-of-scope MFA reset.
- Need section defines user recovery outcome and abuse-prevention constraints.
- Requirement section assigns IDs to expiry, token uniqueness, rate limits, and audit events.
- Architecture section identifies auth service, token store, mailer boundary, and audit logger.
- Detailed design section splits request-reset flow, token issuance, token validation, password update, and notification handling.
- Test design defines acceptance tests, system tests, integration tests around mailer/token store, and unit tests per flow.
- Implementation packets list TDD order for each unit only after all tests are declared.
- Gate review marks packets approved or blocked.

---

## Final reminder

This skill exists to make later implementation boring.

If the plan is strong enough, the eventual implementer should be able to move packet by packet, write tests first, and prove every change back to an approved requirement.
