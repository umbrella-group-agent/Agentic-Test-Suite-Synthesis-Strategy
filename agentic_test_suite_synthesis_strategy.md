# Agentic Test Suite Synthesis Strategy

## Objective

This proposal describes how an AI agent can dynamically generate executable end-to-end (E2E) test suites from **git diffs**, **API specifications**, and related engineering signals. The purpose is to replace static regression-heavy test maintenance with **intent-based test synthesis**, where the system infers what user behavior and contract-level validation should exist for each change.

The proposal covers:

1. Architecture for diff analysis  
2. Mapping code changes to impacted UI/API surface area  
3. Strategy for generating executable Playwright or Cypress test code

---

## 1. Executive Summary

The core idea is to build a multi-stage agent pipeline that transforms code changes into test intent, then transforms intent into executable test assets.

At a high level:

- A **change intelligence layer** parses git diffs, commit metadata, file ownership, and repository structure.
- A **surface mapping layer** links changed code to UI routes, components, backend endpoints, API schemas, domain entities, and business workflows.
- A **test intent planner** determines which behaviors should be validated, what level of testing is appropriate, and whether existing tests should be extended or new tests created.
- A **code generation layer** emits Playwright or Cypress code using project-specific fixtures, selectors, authentication setup, test data conventions, and assertion style.
- A **verification loop** executes generated tests in a sandbox, repairs failures where possible, and only promotes tests that are stable and semantically aligned to the change.

The system should not generate tests purely from syntax-level diffs. It should infer product intent by combining:

- source code diffs
- OpenAPI / GraphQL / protobuf / JSON schema contracts
- frontend route maps and component trees
- test history and flaky test data
- runtime traces from preview deployments
- repository-specific testing conventions

This turns test synthesis from a template fill-in exercise into a controlled program analysis and planning problem.

---

## 2. Design Goals

### Primary goals

- Generate **executable** E2E tests automatically from code changes.
- Focus on **intent**, not just file-level heuristics.
- Detect when to create, update, deprecate, or suppress tests.
- Align generated tests with real user journeys and contract expectations.
- Produce tests that are maintainable within existing engineering workflows.

### Secondary goals

- Reduce manual triage for missing regression coverage.
- Improve change-risk visibility in pull requests.
- Use generated tests as both validation assets and living documentation.
- Support incremental rollout with human review and confidence scoring.

### Non-goals

- Full replacement of all human-authored test strategy.
- Unbounded test generation across the entire application on every commit.
- Generation of brittle UI tests from purely visual heuristics.

---

## 3. System Architecture for Diff Analysis

## 3.1 High-Level Pipeline

```text
Git Diff / PR / Commit Range
        |
        v
[Change Ingestion]
        |
        v
[Semantic Diff Analyzer]
        |
        v
[Impact Mapper]
        |
        v
[Test Intent Planner]
        |
        v
[Test Synthesizer]
        |
        v
[Execution + Repair Loop]
        |
        v
[PR Comment / Test Artifact / CI Gate]
```

The architecture should be decomposed into deterministic analysis components plus agentic reasoning components.

### Deterministic components

These should be used wherever precision matters:

- git diff parsing
- AST diffing
- dependency graph traversal
- route extraction
- API spec parsing
- selector inventory extraction
- code owner lookup
- repository convention discovery

### Agentic components

These should be used where semantic inference is required:

- inferring likely business intent from code changes
- mapping a technical change to affected user workflows
- choosing the best test entry points
- drafting test scenarios and assertions
- proposing data setup and edge cases
- performing repair when first-pass code fails

A robust implementation should minimize hallucination by requiring the agent to reason over structured intermediate representations rather than raw code alone.

---

## 3.2 Change Ingestion Layer

### Inputs

- PR diff or commit range
- changed file list
- commit messages / PR title / PR description
- branch context
- repository metadata
- test framework configuration
- API specification snapshots (before and after)

### Output

A normalized `ChangeSet` object, for example:

```json
{
  "files_changed": [...],
  "frontend_changes": [...],
  "backend_changes": [...],
  "schema_changes": [...],
  "config_changes": [...],
  "deleted_surfaces": [...],
  "risk_score": 0.78,
  "candidate_domains": ["checkout", "payments", "auth"]
}
```

### Required analysis tasks

- Classify files by layer: UI, API, domain, infra, test, schema.
- Detect rename vs edit vs delete.
- Compute change magnitude: lines changed, AST nodes changed, public interface delta.
- Determine whether changes affect behavior, only presentation, or only internal refactor.
- Compare API specs before and after to identify contract deltas.

---

## 3.3 Semantic Diff Analyzer

Raw line-based diffs are insufficient. The analyzer should produce a semantic delta model.

### Recommended methods

#### Frontend

- Parse AST for React / Vue / Angular / Svelte code.
- Detect changes in:
  - routes
  - form fields
  - validation logic
  - conditional rendering
  - feature flags
  - network requests
  - component props and state transitions
  - accessibility labels and `data-testid` usage

#### Backend

- Parse controller, router, service, and domain layers.
- Detect changes in:
  - endpoint signatures
  - request / response payload shape
  - auth requirements
  - status code behavior
  - validation constraints
  - business rules
  - asynchronous side effects

#### API contracts

- Diff OpenAPI, GraphQL schema, JSON Schema, or protobuf definitions.
- Detect:
  - new endpoints
  - removed endpoints
  - modified parameters
  - required-field changes
  - enum expansions
  - response shape changes
  - versioning implications

### Output example

```json
{
  "semantic_changes": [
    {
      "type": "ui_form_field_added",
      "surface": "checkout.shipping-address",
      "field": "companyName",
      "required": false
    },
    {
      "type": "api_response_contract_changed",
      "endpoint": "POST /api/orders",
      "change": "response now includes fraudReviewStatus"
    },
    {
      "type": "validation_rule_changed",
      "surface": "signup.email",
      "change": "stricter domain validation"
    }
  ]
}
```

This semantic representation is what downstream planning should consume.

---

## 3.4 Knowledge Graph / Surface Index

To map changes to testable behavior, the system needs a continuously updated repository model. A graph-based index is appropriate.

### Entities in the graph

- routes
- pages
- UI components
- forms
- buttons / controls
- API endpoints
- domain entities
- feature flags
- analytics events
- existing tests
- selectors
- fixtures
- mock servers
- authentication states

### Example graph relationships

- `Page -> contains -> Component`
- `Component -> triggers -> APIEndpoint`
- `Route -> guarded_by -> AuthPolicy`
- `Form -> validates -> DomainField`
- `ExistingTest -> covers -> Route`
- `PRChange -> impacts -> Component`
- `Endpoint -> belongs_to -> DomainWorkflow`

A graph index allows the system to answer impact questions such as:

- Which user journeys traverse this changed endpoint?
- Which existing Playwright tests already cover this route?
- Which selector inventory applies to this component tree?
- Does this change only affect admin flows or public checkout?

---

## 4. Mapping Changes to UI/API Surface Area

## 4.1 Principle

The mapping problem is the central challenge. The system must infer not just where code changed, but which **observable user behavior** changed.

A change-to-surface mapper should combine three complementary strategies:

1. **Static linkage** from code structure  
2. **Contract linkage** from API/schema definitions  
3. **Runtime linkage** from traces or preview execution

No single strategy is sufficient by itself.

---

## 4.2 Static Linkage

### Frontend mapping

Use source analysis to connect changed files to visible UI surfaces.

Examples:

- changed route definition -> impacted page(s)
- changed component imported by a route-level page -> impacted page and sub-flow
- changed form validation hook -> impacted submission flows
- changed feature flag wrapper -> conditional paths to include or exclude
- changed shared component library token -> possible broad visual regression candidate, but usually not deep E2E expansion unless user behavior changed

### Backend mapping

Map backend changes to frontend flows by tracing:

- route handlers
- client SDK calls
- fetch/axios wrappers
- GraphQL operations
- state management actions
- generated API clients

For example:

- diff in `POST /checkout/confirm` endpoint
- linked to `submitOrder()` in frontend client
- linked to Checkout page submit button
- linked to order confirmation journey
- inferred need for checkout E2E coverage update

---

## 4.3 Contract Linkage via API Specs

API specs provide the cleanest machine-readable abstraction of externally visible backend behavior.

### How to use API specs

- Diff previous and current spec snapshots.
- Normalize changes into structured contract deltas.
- Map endpoints and schema objects to UI workflows and test templates.

### Mapping examples

#### Example A: required request field added

If OpenAPI shows a new required `phoneNumber` field on `POST /users`:

- map to signup / profile creation form
- infer that UI submission should fail if field is omitted
- infer successful path when field is present
- infer validation and error handling paths if frontend is responsible

#### Example B: enum response expanded

If `orderStatus` now includes `UNDER_REVIEW`:

- map to order details page and status badges
- infer rendering assertion for new state
- infer polling or async waiting behavior if state transition occurs after submission

#### Example C: auth scope changed

If endpoint now requires stronger auth scope:

- map to login/session provisioning flow
- infer permission boundary tests
- potentially generate negative-path coverage for unauthorized access

### Recommended implementation detail

Represent spec changes as **testable contract events** rather than plain textual diffs.

Example:

```json
{
  "contract_event": "required_request_field_added",
  "endpoint": "POST /users",
  "field": "phoneNumber",
  "ui_surfaces": ["signup", "profile_edit"],
  "test_implications": [
    "successful submission with valid field",
    "rejection when field missing",
    "field validation message"
  ]
}
```

---

## 4.4 Runtime Linkage

Static mapping will miss dynamic relationships. Runtime instrumentation improves precision.

### Useful runtime signals

- browser traces from preview deployment
- network HAR captures
- console logs
- route transitions
- DOM snapshots
- component render trees
- server request logs correlated by request ID

### Runtime-assisted mapping workflow

1. Launch preview build.
2. Replay a small library of canonical user journeys.
3. Record route transitions and network calls.
4. Correlate changed endpoints/components with observed journeys.
5. Rank journeys by impact probability.

This enables higher-confidence statements like:

- changed endpoint is actually called during checkout review step
- changed component is only rendered for enterprise accounts
- changed feature flag branch is unreachable in default environment

---

## 4.5 Surface Area Classification

Once change mapping is complete, the system should classify impact into testable categories.

### Recommended categories

- **UI navigation**: route, link, redirect, protected route
- **Form interaction**: inputs, validation, submission, error states
- **Data rendering**: tables, badges, summaries, empty states
- **Workflow state machine**: checkout, approval, onboarding, provisioning
- **Permissions and roles**: access control, hidden controls, forbidden actions
- **API contract behavior**: request/response compatibility
- **Async side effects**: polling, webhooks, notifications, background jobs
- **Cross-surface regressions**: same entity rendered across multiple pages

Each category should map to a different generation template and verification strategy.

---

## 4.6 Impact Ranking

Not every diff should produce E2E tests. The planner needs a ranking model.

### Suggested scoring dimensions

- public surface exposure
- user journey criticality
- transactionality / revenue impact
- auth/security sensitivity
- schema compatibility change
- historical defect density
- code churn in area
- prior flaky test history
- blast radius inferred from dependency graph

### Sample decision policy

- **High score**: generate or update E2E tests, run in CI blocking path
- **Medium score**: generate candidate tests, mark as review-required
- **Low score**: suggest unit/integration tests only, skip E2E generation

This prevents the system from creating excessive or low-value browser tests.

---

## 5. Strategy for Generating Executable Test Code

## 5.1 Core Principle

The agent should generate tests from **structured test intents**, not directly from natural language reasoning. A clean intermediate representation is critical.

### Recommended intermediate representation

```json
{
  "test_intent_id": "checkout_add_phone_number_required",
  "type": "form_submission",
  "priority": "high",
  "entry_route": "/checkout",
  "preconditions": [
    "authenticated user",
    "cart with shippable item"
  ],
  "actions": [
    "open checkout",
    "fill shipping address",
    "leave phoneNumber empty",
    "submit form"
  ],
  "assertions": [
    "validation error shown for phoneNumber",
    "POST /orders not sent"
  ],
  "data_dependencies": [
    "customer fixture",
    "cart fixture"
  ],
  "framework": "playwright"
}
```

The code generator then compiles this intent into framework-specific syntax.

---

## 5.2 Generation Stages

### Stage 1: Select target framework and repository conventions

The generator must inspect the repo for:

- Playwright vs Cypress
- TypeScript vs JavaScript
- existing fixture layout
- page object usage
- test naming conventions
- selector strategy (`getByRole`, `data-testid`, custom helpers)
- auth setup pattern
- API mocking approach
- retry/timeouts conventions

Generated code must match the local style to reduce rejection.

### Stage 2: Choose generation pattern

Possible patterns:

- extend existing test file
- create sibling spec for new scenario
- update shared page object + new test
- create API-assisted setup helper + minimal UI path
- add matrixed scenario using parameterized tests

The system should prefer reusing existing abstractions over emitting standalone raw scripts.

### Stage 3: Resolve selectors and actions

Selector resolution should use a strict preference order:

1. existing repository page objects or locators
2. `getByRole` / accessibility queries
3. stable `data-testid`
4. text selectors only as fallback
5. structural CSS/XPath only as last resort

### Stage 4: Resolve test data and environment needs

The generator should decide whether to:

- seed data via API
- seed data via database fixture
- create data through UI only
- mock network calls
- use a synthetic tenant/account/user

For E2E realism, hybrid setup is usually best: backend/API setup + UI validation of the target behavior.

### Stage 5: Emit code

The generator should create:

- imports
- test title
- setup blocks
- action sequence
- assertions
- cleanup if needed
- comments only where they add maintainability

### Stage 6: Execute and repair

After generation:

- run linter
- run typecheck
- execute in isolated environment
- collect stack traces, screenshots, traces, DOM snapshots
- attempt bounded repair loop
- stop after limited iterations

Only promote tests that pass consistently under repeated execution.

---

## 5.3 Playwright-Specific Strategy

Playwright is generally better suited for agentic synthesis because of:

- richer tracing
- deterministic browser control
- better multi-context support
- powerful locator model
- built-in API request support

### Recommended Playwright generation style

- Prefer TypeScript.
- Prefer `test.step()` for meaningful segmentation.
- Use fixtures for auth and seeded state.
- Use `getByRole()` and `getByLabel()` first.
- Use network assertions when relevant but do not over-couple to implementation details.
- Use trace-on-failure for repair loops.

### Example synthesized Playwright test

```ts
import { test, expect } from '@playwright/test';
import { createCartForUser } from '../fixtures/cart';

test('checkout requires phone number before order submission', async ({ page, request, loginAs }) => {
  const user = await loginAs('standard_customer');
  await createCartForUser(request, user.id, { sku: 'SKU-123', quantity: 1 });

  await test.step('Open checkout', async () => {
    await page.goto('/checkout');
    await expect(page.getByRole('heading', { name: /checkout/i })).toBeVisible();
  });

  await test.step('Submit without phone number', async () => {
    await page.getByLabel(/first name/i).fill('Max');
    await page.getByLabel(/last name/i).fill('Mustermann');
    await page.getByLabel(/address/i).fill('Musterstraße 1');
    await page.getByLabel(/city/i).fill('Bochum');
    await page.getByLabel(/postal code/i).fill('44787');
    await page.getByRole('button', { name: /place order/i }).click();
  });

  await test.step('Validate blocking error', async () => {
    await expect(page.getByText(/phone number is required/i)).toBeVisible();
    await expect(page).toHaveURL(/checkout/);
  });
});
```

---

## 5.4 Cypress-Specific Strategy

Cypress remains viable where the repo is already standardized on it.

### Generation adjustments for Cypress

- Reuse custom commands aggressively.
- Respect command chaining style.
- Avoid patterns that are too dependent on arbitrary waits.
- Use intercepts for backend synchronization where standard in the codebase.
- Follow existing selector helpers.

### Example synthesized Cypress test

```ts
describe('Checkout', () => {
  it('requires phone number before order submission', () => {
    cy.loginAs('standard_customer');
    cy.createCart({ sku: 'SKU-123', quantity: 1 });

    cy.visit('/checkout');
    cy.findByRole('heading', { name: /checkout/i }).should('be.visible');

    cy.findByLabelText(/first name/i).type('Max');
    cy.findByLabelText(/last name/i).type('Mustermann');
    cy.findByLabelText(/address/i).type('Musterstraße 1');
    cy.findByLabelText(/city/i).type('Bochum');
    cy.findByLabelText(/postal code/i).type('44787');
    cy.findByRole('button', { name: /place order/i }).click();

    cy.contains(/phone number is required/i).should('be.visible');
    cy.url().should('include', '/checkout');
  });
});
```

---

## 5.5 Scenario Synthesis Logic

A useful planner should generate not one test per diff, but a **compact scenario set** covering the meaningful behavioral delta.

### Suggested scenario classes per impacted surface

#### Happy path

Confirms the changed behavior works in the primary supported flow.

#### Negative path

Confirms validation, permissions, or error handling around the new behavior.

#### Compatibility/regression path

Confirms adjacent previously supported behavior still works.

#### State transition path

Validates workflow change across multi-step or async transitions.

### Example

If an address form adds `phoneNumber`:

- happy path: order submits with valid phone number
- negative path: order blocked without phone number
- compatibility path: existing optional company field still works
- state path: confirmation page renders expected order summary

The planner should cap breadth to prevent combinatorial explosion.

---

## 5.6 Retrieval-Augmented Generation for Test Code

The agent should use repository-aware retrieval before generating code.

### Retrieve relevant assets

- similar test files in same domain
- page objects
- fixture helpers
- selector utilities
- auth helpers
- API client wrappers
- mocking patterns
- coding conventions from nearby tests

### Why this matters

Without retrieval, generated tests may be syntactically valid but socially incompatible with the codebase. Retrieval grounds the generator in:

- naming conventions
- project-specific helper APIs
- environment assumptions
- existing abstractions

This significantly improves mergeability.

---

## 5.7 Validation and Self-Repair Loop

Generation without verification will create noise. The system needs a bounded repair cycle.

### Validation pipeline

1. Static validation  
   - parse
   - lint
   - typecheck

2. Runtime validation  
   - run target test only
   - capture screenshot / trace / video / console / network logs

3. Semantic validation  
   - confirm assertion actually corresponds to intended behavior
   - avoid false positives like checking only route navigation when data state matters

4. Stability validation  
   - rerun N times in CI-like conditions
   - reject flaky artifacts

### Repair loop triggers

- selector not found
- navigation path outdated
- auth/setup failed
- fixture mismatch
- timing issue
- assertion too weak or too strict

### Repair loop data sources

- trace viewer artifacts
- DOM snapshots
- error stack traces
- network request failures
- repository locator patterns

Repairs should be constrained. After a small number of failed attempts, the system should emit a draft for human review rather than silently forcing a weak test.

---

## 6. Proposed Internal Data Models

## 6.1 ChangeSet

```json
{
  "pr_id": 1421,
  "repo": "web-app",
  "files": [],
  "semantic_changes": [],
  "contract_changes": [],
  "risk": {},
  "linked_surfaces": []
}
```

## 6.2 SurfaceImpact

```json
{
  "surface_id": "checkout-page",
  "surface_type": "route",
  "affected_components": ["ShippingForm", "OrderSummary"],
  "affected_endpoints": ["POST /orders"],
  "user_journeys": ["guest checkout", "logged-in checkout"],
  "confidence": 0.91
}
```

## 6.3 TestIntent

```json
{
  "intent_id": "orders_phone_required_negative",
  "journey": "logged-in checkout",
  "priority": "high",
  "preconditions": [],
  "actions": [],
  "assertions": [],
  "test_type": "e2e",
  "framework": "playwright",
  "confidence": 0.87
}
```

## 6.4 GeneratedArtifact

```json
{
  "file_path": "tests/e2e/checkout/phone-required.spec.ts",
  "status": "generated",
  "execution_result": "passed",
  "repair_attempts": 1,
  "stability_score": 0.93
}
```

---

## 7. End-to-End Workflow Example

Assume a PR introduces:

- a new required field `phoneNumber` on checkout shipping form
- OpenAPI change marking `phoneNumber` required on `POST /orders`
- UI validation copy update

### Pipeline behavior

#### Step 1: Diff analysis

- frontend component change detected in `ShippingForm.tsx`
- validation schema updated in `checkoutSchema.ts`
- API spec diff shows required request field added

#### Step 2: Surface mapping

- changed form belongs to `/checkout`
- submit action calls `POST /orders`
- user journey linked: logged-in checkout, guest checkout

#### Step 3: Intent planning

Candidate intents:

- successful order with phone number
- blocking validation without phone number
- backward compatibility for saved address autofill

#### Step 4: Code generation

- retrieve existing checkout Playwright tests
- extend local cart fixture
- generate new spec file or add scenario to existing spec

#### Step 5: Validation

- test fails first run due to selector mismatch
- repair loop switches from label text to existing page object locator
- rerun passes three consecutive times

#### Step 6: Output

- commit generated spec as PR suggestion or bot branch
- attach explanation of why scenario was generated
- include confidence score and impacted surfaces summary

---

## 8. Operational Deployment Model

## 8.1 Where this runs

Recommended deployment points:

- CI on pull request open/update
- optional local developer CLI
- nightly reconciliation job for missed coverage

### Preferred flow in CI

1. PR opened or updated
2. Analyzer builds semantic change model
3. Planner determines whether test generation is warranted
4. Generator emits candidate tests in ephemeral workspace
5. Tests run against preview environment
6. Successful artifacts are proposed as:
   - bot-authored commit
   - PR patch suggestion
   - downloadable artifact

---

## 8.2 Human-in-the-Loop Modes

Recommended rollout strategy:

### Mode 1: advisory only

System comments on PR with:

- impacted user journeys
- suggested tests
- risk score
- no code written yet

### Mode 2: draft generation

System creates candidate spec files for review.

### Mode 3: auto-promote on high confidence

System commits generated tests automatically when:

- confidence exceeds threshold
- tests pass and are stable
- area is enrolled for autonomous generation

This staged adoption reduces mistrust and noisy output.

---

## 9. Guardrails and Failure Modes

## 9.1 Common failure modes

- over-generation of low-value tests
- brittle selectors
- incorrect business intent inference
- duplicate coverage of existing tests
- false mapping from backend change to UI flow
- generation against non-deterministic environments
- creating tests for refactors with no behavioral impact

## 9.2 Guardrails

- require semantic change classification before E2E generation
- compare against existing test coverage graph to avoid duplication
- enforce selector stability rules
- cap scenario count per PR
- require execution success plus rerun stability
- attach confidence and rationale to every generated artifact
- downgrade to human review when uncertainty is high

---

## 10. Recommended Implementation Stack

## 10.1 Analysis layer

- git diff parser
- Tree-sitter or language-native AST parsers
- OpenAPI / GraphQL schema diff tooling
- code property graph or lightweight dependency graph
- repository embedding index for retrieval

## 10.2 Agent layer

- planner agent for intent inference
- codegen agent grounded in retrieved examples
- repair agent using execution artifacts
- ranking model or rules engine for prioritization

## 10.3 Execution layer

- ephemeral preview environment
- Playwright or Cypress runner
- trace/video/screenshot capture
- containerized isolated execution

## 10.4 Storage

- graph store or relational metadata index for surfaces and coverage
- artifact store for traces and generated specs
- historical feedback store for acceptance/rejection learning

---

## 11. Practical Heuristics for High-Quality Output

The following heuristics materially improve usefulness:

### Generate only when at least one is true

- public route behavior changed
- API contract changed in externally visible way
- form validation changed
- permission model changed
- workflow state transition changed
- critical transaction path changed

### Prefer updating existing tests when at least one is true

- impacted route already has a stable spec file
- changed surface is already modeled in page object layer
- change adds a variant of an existing scenario

### Prefer new tests when at least one is true

- new user journey introduced
- new route or form introduced
- new API state or permission boundary introduced
- existing coverage absent or too indirect

### Avoid E2E generation when

- change is pure styling
- internal refactor has no observable effect
- only analytics event names changed
- testability infrastructure is missing and confidence is low

---

## 12. Success Metrics

To evaluate the system, track both engineering and test quality outcomes.

### Coverage metrics

- percentage of behavior-affecting PRs receiving valid generated test intents
- percentage of impacted critical journeys covered
- reduction in uncovered regressions escaping to production

### Efficiency metrics

- developer time saved on test authoring
- review acceptance rate of generated tests
- median repair iterations per successful artifact

### Quality metrics

- pass rate of generated tests on first execution
- flaky rate of generated tests vs human-authored baseline
- duplicate coverage rate
- false-positive generation rate

### Trust metrics

- reviewer acceptance / modification / rejection ratio
- number of manually suppressed suggestions

---

## 13. Recommended Phased Rollout

### Phase 1: Analysis only

Build semantic diffing, API diffing, and impact mapping. Output PR reports without generating code.

### Phase 2: Intent generation

Emit structured test intents and scenario suggestions. Compare against human reviewer judgment.

### Phase 3: Draft code generation

Generate Playwright/Cypress code for one or two high-value domains such as auth, checkout, or account creation.

### Phase 4: Execution and repair

Run generated tests in preview environments and support bounded self-repair.

### Phase 5: Controlled autonomy

Allow automatic commits for mature domains with high confidence and low flakiness.

---

## 14. Final Recommendation

The most effective implementation is not a single LLM that reads a diff and writes a test. It is a **hybrid agentic system** with:

- deterministic semantic diff extraction
- repository-aware surface mapping
- structured intent planning
- retrieval-grounded code generation
- execution-based verification and repair

The critical architectural decision is to treat test generation as a pipeline of **change understanding -> impact mapping -> intent synthesis -> executable code emission -> validation**.

If implemented this way, the system can move E2E automation from static coverage maintenance toward adaptive, intent-based validation aligned to real product evolution.

---

## 15. Concise Proposed Deliverable Structure for an Engineering Team

For practical adoption, the implementation can be organized into these services/modules:

1. **Diff Analyzer Service**  
   Parses git diffs, AST deltas, and API spec diffs.

2. **Surface Graph Indexer**  
   Maintains mappings between routes, components, endpoints, entities, and tests.

3. **Intent Planner**  
   Converts semantic changes into ranked test intents.

4. **Test Generator**  
   Produces Playwright or Cypress code using retrieval from local test assets.

5. **Execution and Repair Worker**  
   Runs generated tests, captures artifacts, and performs bounded correction.

6. **CI/PR Integration Layer**  
   Publishes reports, patch suggestions, generated files, and confidence metadata.

This modular structure keeps the system explainable, tunable, and operationally safe.

