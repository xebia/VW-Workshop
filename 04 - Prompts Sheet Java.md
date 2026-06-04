# GitHub Copilot CLI Prompt Sheet (Java)

## Workshop: From Idea to Running App

Use this sheet during the workshop to ask GitHub Copilot CLI for help.

The pattern is simple:

```text id="java001"
Ask clearly.
Constrain the scope.
Inspect the output.
Review the diff.
Build and test.
Reject what does not fit.
```

---

# 1. Setup and Environment

## Validate local tools

```text id="java002"
Explain how to verify that Java 21, Maven, Git, GitHub CLI, and GitHub Copilot CLI are installed correctly on Mac.
```

## Explain a command before running it

```text id="java003"
Explain this command and each option before I run it:

[paste command here]
```

## Troubleshoot missing command

```text id="java004"
I am on Windows and this command is not recognized:

[paste command here]

Explain what is missing and suggest the smallest safe fix.
```

---

# 2. Planning the App

## Create the workshop implementation plan

```text id="java005"
/plan Create a step-by-step implementation plan for a Java 21 Vaadin Web App called PersonalFinanceApp.

Use:
- Java 21
- Spring Boot 3
- Vaadin
- Spring Data JPA (Hibernate)
- SQLite
- Income and expense transactions
- Categories
- Add transaction form
- Transaction list
- Monthly summary
- Basic unit tests with JUnit 5

Exclude:
- Authentication
- Charts
- GitHub Actions
- Pull request workflow
- Cloud deployment
- Advanced reporting

Keep the plan realistic for a 2-hour workshop.
```

## Simplify the plan

```text id="java006"
Simplify the plan. Keep only what is needed for a small local Vaadin app with Spring Data JPA, SQLite, transactions, categories, monthly summary, and basic tests.
```

## Push back on scope creep

```text id="java007"
This is too much for the workshop scope. Remove unnecessary complexity and keep the solution small, readable, and realistic for a 2-hour hands-on session.
```

---

# 3. Copilot CLI Commands

## Discover available commands

```text id="java008"
Show me the available GitHub Copilot CLI commands and explain when I should use each one during this workshop.
```

## Use /model

```text id="java009"
/model
```

Follow-up:

```text id="java010"
Explain which available model is best suited for Java, Spring Boot, and Vaadin coding tasks in this workshop.
```

## Use /agent

```text id="java011"
/agent
```

Follow-up:

```text id="java012"
Explain when I should use the Java Expert agent and when I should use the Code Review Agent.
```

## Use /skills

```text id="java013"
/skills
```

Follow-up:

```text id="java014"
Explain how the java-best-practices and java-async skills should guide work on Spring Boot, Vaadin, JPA, SQLite, and tests.
```

## Use /diff

```text id="java015"
/diff
```

Follow-up:

```text id="java016"
Review this diff and identify only practical issues:
- bugs
- wrong assumptions
- unnecessary complexity
- missing tests
- JPA mistakes
- Vaadin mistakes
```

## Use /resume

```text id="java017"
/resume
```

Follow-up:

```text id="java018"
Resume the previous task and summarize where we stopped before making more changes.
```

## Use /delegate

```text id="java019"
/delegate Create basic unit tests for the transaction summary service. Focus only on income total, expense total, and balance calculation.
```

## Use /fleet

```text id="java020"
/fleet
```

Follow-up:

```text id="java021"
Show how this task could be split across implementation, testing, and review agents. Do not make changes yet.
```

## Use /mcp

```text id="java022"
/mcp
```

Follow-up:

```text id="java023"
Explain how MCP could provide external context for a Java and Spring development workflow. Keep it conceptual for this workshop.
```

## Use /remote

```text id="java024"
/remote
```

Follow-up:

```text id="java025"
Explain when remote execution would be useful for this kind of development workflow. Do not move this project to a remote environment.
```

## Use /experimental

```text id="java026"
/experimental
```

Follow-up:

```text id="java027"
List relevant experimental features for this workflow and explain the risk of relying on them.
```

---

# 4. Copilot Instructions File

## Create project-level copilot instructions

```text id="java028"
Create a .github/copilot-instructions.md file for this project.

This is a Java 21 Vaadin Web App called PersonalFinanceApp.

Include these instructions for Copilot:
- This is a simple local-first Vaadin Web App using Java 21, Spring Boot 3, Spring Data JPA (Hibernate), and SQLite
- Keep all code simple and readable
- Do not add authentication, charts, GitHub Actions, cloud deployment, or advanced reporting
- Use Spring Data JPA directly through a small application service, no custom repository abstraction layer
- Do not add CQRS, event sourcing, Clean Architecture, DDD layers, or mediator patterns
- Use JUnit 5 for tests
- Place models in a model package
- Place data access in a data package
- Place services in a service package
- Use BigDecimal for money amounts
- Prefer async operations using CompletableFuture or Spring @Async where appropriate
```

## Review and fix copilot instructions

```text id="java029"
Review the copilot-instructions.md file. Remove anything out of scope and keep only practical project-level instructions for a simple Vaadin finance app.
```

## Add a new convention to copilot instructions

```text id="java030"
Add the following convention to the existing .github/copilot-instructions.md file:

[describe the convention here]

Keep the file concise and do not duplicate existing instructions.
```

---

# 5. Create the Java App

## Ask for scaffold commands

```text id="java031"
Suggest the PowerShell commands to create a working folder, scaffold a Java 21 Spring Boot Vaadin app named PersonalFinanceApp, and run it locally.

Use Maven and include dependencies for:
- Vaadin
- Spring Web
- Spring Data JPA
- SQLite JDBC
- Validation
- Spring Boot Test

Keep the commands copy-paste friendly for Windows.
```

## Explain build command

```text id="java032"
Explain this command and what files it creates:

mvn -N io.takari:maven:wrapper
```

## Clean starter content

```text id="java033"
Suggest the smallest safe cleanup for the default Spring Boot + Vaadin starter so it is ready for a Personal Finance App. Do not remove required files.
```

---

# 6. Domain Model

## Create finance models

```text id="java034"
Using the Java Expert agent, create a simple domain model for a personal finance app.

Requirements:
- Transaction entity with id, date, description, amount, type, categoryId, and category
- Category entity with id, name, and transactions
- TransactionType enum with INCOME and EXPENSE
- Amount must be positive
- Description is required
- Keep the code simple and idiomatic Java
- Place the files in a model package
```

## Review generated domain model

```text id="java035"
Review the generated domain model.

Check for:
- wrong package names
- unnecessary abstraction
- JPA mapping problems
- missing relationships
- incorrect money type
- missing validation
- anything outside the workshop scope

Suggest the smallest safe fixes only.
```

## Remove overengineering

```text id="java036"
Remove unnecessary complexity from the domain model. Keep only Transaction, Category, and TransactionType for a simple local finance app.
```

---

# 7. Spring Data JPA and SQLite

## Add JPA and SQLite

```text id="java037"
Using the java-best-practices skill, help me add Spring Data JPA (Hibernate) with SQLite to this Vaadin app.

I need:
- Required Maven dependencies
- App configuration in application.properties
- EntityManager / JPA setup through Spring Boot defaults
- SQLite connection URL using a local file named personalfinance.db with a stable resolved path, not one that depends on the current working directory
- Spring Data repositories in a data package
- Basic category seed data required by the transaction form
- Hibernate schema management approach suitable for a local workshop app

Keep the architecture simple.
```

## Explain Maven dependency command

```text id="java038"
Explain how to add a new Maven dependency for SQLite JDBC and verify it is active in this project.
```

## Explain Hibernate setting

```text id="java039"
Explain this property and its impact in a local workshop app:

spring.jpa.hibernate.ddl-auto=update
```

## Troubleshoot startup error

```text id="java040"
Explain this Spring Boot startup or database error and suggest the smallest safe fix:

[paste error here]
```

## Review persistence setup

```text id="java041"
Review the JPA and SQLite setup.

Check:
- datasource URL
- entity mappings
- repository definitions
- seed data
- unnecessary abstraction layers
- wrong package structure

Suggest only practical fixes.
```

---

# 8. Transaction Service

## Create service

```text id="java042"
Create a simple transaction service for this Vaadin app.

Requirements:
- Add a transaction
- Get all transactions ordered by date descending
- Calculate current month income total
- Calculate current month expense total
- Calculate current month balance
- Use Spring Data JPA repositories
- Keep the service simple
- Avoid extra architecture layers
```

## Register service

```text id="java043"
Show me how to register TransactionService in Spring Boot so it can be injected into Vaadin views.
```

## Review service

```text id="java044"
Review the TransactionService.

Check:
- correct monthly filtering
- correct income total
- correct expense total
- balance equals income minus expenses
- no unnecessary abstractions
- easy testability

Suggest the smallest safe improvements.
```

## Fix wrong balance

```text id="java045"
The app builds, but the monthly balance is wrong.

Expected behavior:
- Income increases the balance
- Expenses decrease the balance

Review the summary calculation and suggest the smallest fix.
```

---

# 9. Vaadin UI

## Create transactions view

```text id="java046"
Using the Java Expert agent and java-best-practices skill, create a simple Vaadin view for managing transactions.

Requirements:
- Route: /transactions
- Form to add a transaction
- Fields: date, description, amount, type, category
- Save transaction to SQLite through TransactionService
- Show a list of existing transactions ordered by date descending
- Show current month income total
- Show current month expense total
- Show current month balance
- Keep the UI simple
- Avoid charts and authentication
```

## Add navigation link

```text id="java047"
Add a navigation link to the Transactions view in the Vaadin app navigation menu.
```

## Simplify Vaadin view

```text id="java048"
Simplify this Vaadin view. Keep the UI readable and remove unnecessary complexity. Do not add charts, authentication, or advanced reporting.
```

## Refactor logic out of UI

```text id="java049"
Review this Vaadin view. If there is too much business logic in the UI class, extract transaction summary logic into a simple service. Keep the UI readable.
```

## Debug Vaadin error

```text id="java050"
Explain this Vaadin or Spring UI error and suggest the smallest safe fix:

[paste error here]
```

---

# 10. Build and Debug

## Explain build error

```text id="java051"
Explain this Java build error and suggest the smallest safe fix:

[paste error here]
```

## Explain runtime error

```text id="java052"
Explain this runtime error and suggest the smallest safe fix:

[paste error here]
```

## Ask for minimal fix

```text id="java053"
Suggest the smallest safe fix. Do not redesign the app.
```

## Ask for no scope expansion

```text id="java054"
Fix the issue without adding authentication, charts, GitHub Actions, cloud deployment, or extra architecture layers.
```

---

# 11. Unit Tests

## Create test classes

```text id="java055"
Create basic JUnit 5 tests for this project.

Requirements:
- Test transaction summary logic
- Cover income total
- Cover expense total
- Cover balance calculation
- Keep tests simple and readable
- Do not add UI tests
```

## Generate specific tests

```text id="java056"
Create three JUnit 5 tests for transaction summary logic:
1. Income total is calculated correctly
2. Expense total is calculated correctly
3. Balance equals income minus expenses

Keep the tests simple.
```

## Explain test failure

```text id="java057"
Explain this test failure and suggest the smallest safe fix:

[paste failure here]
```

## Simplify tests

```text id="java058"
Simplify these tests. Use clear JUnit 5 tests for income total, expense total, and balance only.
```

---

# 12. Code Review

## Use fleet mode for coordinated review

```text id="java059"
/fleet Review the PersonalFinanceApp project. Coordinate these tasks:
1. Use the Java Expert agent to check for code improvements in the service and model layers
2. Use the Code Review Agent to review the full project for correctness, simplicity, and Java best practices
3. Summarize the findings and suggest only practical, small improvements

Do not rewrite everything. Keep the changes small and safe.
```

## Use Code Review Agent

```text id="java060"
Using the Code Review Agent, review the current project.

Focus on:
- correctness
- simplicity
- Java and Spring Boot best practices
- JPA usage
- test coverage
- unnecessary complexity
- bugs or risky assumptions

Do not rewrite everything. Suggest only practical improvements.
```

## Ask for prioritized review

```text id="java061"
Prioritize the review findings.

Group them as:
1. Must fix
2. Should fix
3. Can ignore for this workshop

Do not suggest large architecture changes.
```

## Ask for safe fixes

```text id="java062"
Apply only the must-fix items. Keep the changes small and easy to review.
```

## Review generated fixes

```text id="java063"
/diff
```

Follow-up:

```text id="java064"
Review this diff and tell me whether the changes are safe, scoped, and aligned with the workshop requirements.
```

---

# 13. README Generation

## Generate README

```text id="java065"
Use the custom README prompt to generate a README for this project.

Include:
- Project overview
- Features
- Tech stack
- How to run locally
- How to configure SQLite
- How to run tests
- Workshop context
```

## Correct README hallucinations

```text id="java066"
Review this README and remove anything that is not implemented in the project. Keep it accurate and concise.
```

## Improve setup instructions

```text id="java067"
Improve the README setup section for Windows developers. Include only the commands required to build, run, and test the app.
```

---

# 14. Plugins Gallery and Extensions

## Plugins Gallery explanation

```text id="java068"
Explain how the GitHub Copilot Plugins Gallery fits into a Copilot CLI workflow with agents, skills, prompts, plugins, MCP, and external tools.
```

## Extension safety check

```text id="java069"
When evaluating a plugin from the GitHub Copilot Plugins Gallery, what should I check before using it in a development workflow?
```

## Plugin positioning

```text id="java070"
Explain the difference between a custom agent, a skill, a custom prompt, a plugin, and MCP in practical terms.
```

---

# 15. Anti-Scope-Creep Prompts

Use these whenever Copilot tries to overbuild.

## Keep it simple

```text id="java071"
Keep this simple. This is a local workshop app, not an enterprise application.
```

## Remove authentication

```text id="java072"
Remove authentication. This app has no users and no login.
```

## Remove charts

```text id="java073"
Remove charts. Show totals as simple text values.
```

## Remove GitHub Actions

```text id="java074"
Remove GitHub Actions. CI/CD is out of scope for this workshop.
```

## Remove cloud deployment

```text id="java075"
Remove cloud deployment. This app runs locally only.
```

## Remove custom repository abstraction

```text id="java076"
Remove custom repository abstraction. Use Spring Data JPA directly through a small application service.
```

## Avoid architecture theater

```text id="java077"
Do not add CQRS, event sourcing, Clean Architecture, DDD layers, mediator patterns, or unnecessary abstractions. Keep the app small and readable.
```

---

# 16. Final Validation Prompts

## Validate project against requirements

```text id="java078"
Review the current project against the workshop requirements.

Required:
- Java 21
- Spring Boot 3
- Vaadin Web App
- .github/copilot-instructions.md
- Spring Data JPA (Hibernate)
- SQLite
- income and expense transactions
- categories
- add transaction form
- transaction list
- monthly summary
- basic unit tests with JUnit 5
- README

Out of scope:
- authentication
- charts
- GitHub Actions
- cloud deployment

List what is complete, missing, or out of scope.
```

## Ask for final cleanup

```text id="java079"
Suggest a final cleanup pass for this workshop project. Only include small improvements that reduce bugs or improve readability.
```

## Confirm run commands

```text id="java080"
List the final PowerShell commands to build, test, and run this app locally on Windows.
```

---

# Recommended Copilot CLI Workflow

Use this loop throughout the workshop:

```text id="java081"
1. Use /plan for multi-step work.
2. Use /agent for specialized help.
3. Use /skills for reusable Java guidance.
4. Ask for commands.
5. Ask Copilot to explain commands before running them.
6. Apply small changes.
7. Use /diff.
8. Build.
9. Test.
10. Use /fleet to coordinate review and improvements.
11. Reject scope creep.
```

---

# Bad Prompts vs Better Prompts

## Bad

```text id="java082"
Build the app.
```

## Better

```text id="java083"
Create a simple Vaadin view for adding income and expense transactions. Use the existing TransactionService. Keep the UI simple and avoid charts or authentication.
```

## Bad

```text id="java084"
Fix this.
```

## Better

```text id="java085"
Explain this build error and suggest the smallest safe fix:

[paste error]
```

## Bad

```text id="java086"
Make it professional.
```

## Better

```text id="java087"
Improve readability without changing the architecture. Keep the app small and suitable for a 2-hour workshop.
```

## Bad

```text id="java088"
Add tests.
```

## Better

```text id="java089"
Create three JUnit 5 tests for transaction summary logic: income total, expense total, and balance equals income minus expenses.
```

---

# Final Rule

Copilot CLI can speed up your work, but it does not remove your responsibility.

Before accepting output, always ask:

```text id="java090"
Is this correct?
Is this scoped?
Is this readable?
Can I test it?
Did it add anything I did not ask for?
```