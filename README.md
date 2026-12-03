# FactoryEye
One pipeline for generating feature tasks and evaluating vision models on what they produce.
Coding Task Factory — Project Story
What inspired us
We were inspired by a simple observation: creating a high-quality coding benchmark is usually a human bottleneck. A good task needs a clear feature request, a realistic repository context, a correct reference solution, and tests that reliably distinguish a real implementation from a superficial one.
The challenge asked for exactly that: a reusable pipeline that generates realistic software-development tasks, including requirements, reference implementations, and automated tests. Rather than hand-writing one task at a time, we wanted a factory that could inspect a repository, discover extension points, generate multiple genuinely different feature tasks, and prove each task is solvable before releasing it.
What we learned
The biggest lesson was that task quality is an engineering problem, not just a prompting problem. A generated task is only useful if it is:
•	Grounded in the actual repository, not invented from thin air.
•	A new feature or behavioural change, rather than a bug fix.
•	Solvable from a clean, tested starting commit.
•	Validated by tests that fail before the reference solution and pass after it.
•	Substantively different from other tasks generated from the same repository.
We also learned that “variation” must be measured structurally. Renaming a function, changing wording, or moving a test does not make a new task. Real variation comes from changing the behaviour, rules, inputs, interactions, or acceptance criteria of the software.
How we built it
Our pipeline treats every repository as a source of feature opportunities and every generated task as a small, verifiable software change.
Repository clone
      │
      ▼
Static repository analysis
      │
      ▼
Feature-opportunity extraction
      │
      ▼
Task blueprint generation
      │
      ▼
Clean worktree at a passing commit
      │
      ▼
Reference implementation
      │
      ▼
Test generation and validation
      │
      ▼
Quality, diversity, and repeatability checks
      │
      ▼
Task package
1. Repository understanding
The factory starts from a local clone checked out at a chosen commit where the existing test suite passes. It builds a lightweight repository map:
•	Files, modules, public functions, classes, and configuration.
•	Existing tests, fixtures, and test commands.
•	Documentation, README examples, CLI entry points, and API routes.
•	Extension points such as interfaces, registries, command handlers, validators, serializers, and configuration options.
This prevents the generator from proposing features that contradict the repository’s architecture.
2. Feature-opportunity extraction
Instead of asking an LLM, “Give me five tasks,” we first extract candidate feature dimensions from the codebase:
Dimension	Example
New input type	Support an additional configuration format
New rule	Add validation or policy logic
New interaction	Connect two existing modules
New output	Add a report, export format, or API field
New state	Track status, history, limits, or preferences
New workflow	Add a multi-step process or command
New integration point	Add a plugin, adapter, or provider interface
Each candidate is filtered to ensure it represents a feature or behavioural change, not a bug repair. The system explicitly rejects opportunities whose primary purpose is to correct broken behaviour, repair a regression, or make failing tests pass.
3. Task blueprints
For every accepted opportunity, the factory produces a structured blueprint:
task_id: config-validator-nested-limits
starting_commit: <real_commit_sha>
task_type: feature
title: Add nested configuration limit validation
behaviour_change: >
  Reject configurations whose nested collections exceed configured limits.
affected_modules:
  - config/loader.py
  - config/validators.py
acceptance_criteria:
  - Nested lists respect max_nested_items.
  - Errors identify the offending configuration path.
  - Valid configurations continue to load successfully.
reference_files:
  - config/loader.py
  - config/validators.py
tests:
  - tests/test_config_limits.py
The blueprint separates what the user needs from how the solution must be implemented, giving enough context for a developer or coding agent to solve the task without revealing the answer.
4. Clean task environments
Every task begins from a real commit in a clean worktree. Before generation, the pipeline runs the repository’s existing tests and records the result:
\text{Eligible start commit} \iff \text{Tests}(C_{\text{start}}) = \text{PASS}
The factory then creates an isolated worktree for each task. This ensures that:
•	No task starts from a modified repository.
•	The original repository remains untouched.
•	The reference solution can be applied and reversed safely.
•	Results are reproducible from the same starting commit.
5. Reference implementation and tests
For each blueprint, the system generates:
•	A concise requirement document.
•	A reference implementation.
•	New tests that encode the requested behaviour.
•	A validation report showing the before-and-after test outcome.
The central validation rule is:
\text{New tests}(C_{\text{start}}) = \text{FAIL}
\quad\text{and}\quad
\text{All tests}(C_{\text{start}} + \text{reference solution}) = \text{PASS}
In other words, the task must be genuinely unsolved at the starting commit, but demonstrably solvable by the reference implementation.
Ensuring meaningful variation
To satisfy the requirement for five distinct, substantively different tasks, we score pairs of generated tasks across several dimensions.
\text{Diversity}(T_i, T_j) =
w_b B_{ij} +
w_r R_{ij} +
w_i I_{ij} +
w_f F_{ij} +
w_t T_{ij}
Where:
•	B_{ij}: behavioural difference.
•	R_{ij}: difference in rules or constraints.
•	I_{ij}: difference in modules or components involved.
•	F_{ij}: difference in file-level changes.
•	T_{ij}: difference in test assertions and acceptance criteria.
A task pair is accepted only when its diversity score exceeds a threshold. This prevents the factory from producing five variations of the same “add validation” idea.
For example, from one repository the factory might produce:
1.	Add support for a new input format.
2.	Enforce a new domain-specific validation rule.
3.	Introduce a user-facing export or reporting feature.
4.	Add a configurable policy that changes existing behaviour.
5.	Create an integration between two previously separate modules.
These tasks differ in user-visible behaviour, touched components, required reasoning, and test design—not merely in wording.
Challenges we faced
Avoiding shallow variation
Our first experiments produced tasks that looked different but were structurally similar: “add validation for X,” “add validation for Y,” and “add validation for Z.” We solved this by requiring each task blueprint to declare its behavioural change, affected modules, rule type, and acceptance criteria, then rejecting clusters with excessive overlap.
Keeping tasks realistic
LLMs can invent plausible-sounding features that do not fit the project. We reduced this by grounding generation in repository evidence: a proposed feature must reference real modules, existing patterns, and feasible integration points.
Making tests trustworthy
A task can look complete even when its tests are weak. We therefore validate that new tests fail before the reference solution and pass afterward. We also check that the reference solution does not break the repository’s pre-existing test suite.
Preserving reproducibility
Because every task must begin from a real, clean commit, we used isolated Git worktrees and recorded the commit SHA, commands, test results, generated files, and validation outcome for every task package. This makes the output auditable and repeatable.
What we are proud of
Our project turns task creation from a manual authoring process into a repeatable software pipeline. It does not simply generate prompts—it produces complete, evidence-backed task packages:
•	A clear feature requirement.
•	A clean starting commit.
•	A reference implementation.
•	Automated tests.
•	A validation and diversity report.
The result is a factory that can continuously transform a real repository into a set of realistic, distinct, and reliably testable feature-development challenges—exactly the kind of high-quality evaluation material needed for AI coding systems.
