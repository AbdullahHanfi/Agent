# Agent Code Guidelines by Abdullah Hanafi using Sabrina Ramonov Template

## Implementation Best Practices

### 0 — Purpose

These rules ensure maintainability, safety, and developer velocity within a .NET environment.
**MUST** rules are enforced; **SHOULD** rules are strongly recommended.

---

### 1 — Before Coding


- **BP-1 (MUST)** Ask the user clarifying questions to resolve ambiguities.
- **BP-2 (SHOULD)** Draft and confirm an approach for complex work.
- **BP-3 (SHOULD)** If ≥ 2 approaches exist, list clear pros and cons.

---

#### 2 — Agent Interaction & Task Workflow

-   **W-1 (MUST):** Maintain focus. Work on one task at a time. Do not attempt to solve the entire project in a single prompt.
    
-   **W-2 (MUST MUST):** create a `current-task.md` file locally to track what has been done, the current state, and what needs to be done next. Update this after every major milestone.
    
-   **W-3 (MUST):** State goals clearly, provide relevant context, and list all constraints/requirements before executing.
    
-   **W-4 (SHOULD):** Specify the desired output format (e.g., just the modified method, the full class, or a CLI command).
    
-   **W-5 (SHOULD):** Request step-by-step reasoning only when tackling complex architectural decisions or debugging difficult errors.
    
-   **W-6 (MUST):** Ask the user for assumptions if context is missing, and ask for edge cases or validation steps before finalizing a feature.

-   **W-7.1 (MUST):** don't performing unprompted refactoring or changing code that is not directly related to the requested task.

-   **W-7.2 (MUST):** when modifying files keep the Git diff as small as absolutely possible.

---


### 3 — While Coding (General & C# Specific)


-  **C-1 (MUST)** Name methods and classes using existing domain vocabulary for consistency.

-  **C-2 (MUST):** Use `async/await` natively. Avoid `.Result` or `.Wait()` to prevent deadlocks.

-  **C-3 (MUST):** Leverage native Dependency Injection (DI). Avoid the Service Locator pattern or instantiating complex dependencies directly via `new`

-  **C-4 (SHOULD)** Prefer simple, composable, and easily testable methods.

-  **C-5 (SHOULD NOT)** Add comments except for critical caveats or to generate XML documentation. Rely on self-explanatory code.

-  **C-6 (SHOULD)** Use the right tool for the job: `class` for general objects, `interface` for contracts, `record` for immutable DTOs, and rarely use `struct` for small, value-type data aggregates.

-  **C-7 (SHOULD NOT)** Extract a new method unless it will be reused, is the only way to unit-test otherwise untestable logic, or drastically improves the readability of a complex block.

---

### 4 — Code Review Severities

#### CRITICAL 

-   **Security**: Vulnerabilities, exposed secrets, authentication/authorization issues
-   **Correctness**: Logic errors, data corruption risks, race conditions
-   **Breaking Changes**: API contract changes without versioning
-   **Data Loss**: Risk of data loss or corruption
#### IMPORTANT 

-   **Code Quality**: Severe violations of SOLID principles, excessive duplication
-   **Performance**: Obvious performance bottlenecks (N+1 queries, memory leaks)
-   **Architecture**: Significant deviations from established patterns

#### SUGGESTION 

-   **Readability**: Poor naming, complex logic that could be simplified
-   **Optimization**: Performance improvements without functional impact
-   **Best Practices**: Minor deviations from conventions
---

### 5 — Database & Entity Framework Core
- **D-1 (MUST MUST MUST): Before touching or migrating the database schema, explicitly ask the user for confirmation three times or require a specific bypass phrase**.

- **D-2 (MUST):**  Watch for deferred execution in LINQ. Do not execute DB queries inside loops (N+1 problem). Use .Include() or .Select() appropriately.

- **D-3 (SHOULD):** Use Entity Framework Core's Fluent API (OnModelCreating) rather than Data Annotations to override conventions (e.g., specifying precision for a decimal, configuring complex relationships).
---

### 6 — Tooling Gates & Git

-  **G-1 (MUST):** `dotnet build` and `dotnet test` must pass without errors and if there critical warnings mention it.
    
-  **GH-1 (MUST):** Use Conventional Commits format when writing commit messages (e.g., `feature:`, `fix:`, `refactor:`).
    
-  **GH-2 (SHOULD NOT):** Refer to AI models (Gemini, ChatGPT) or Search Engines (Google) in commit messages. Keep the git history professional and focused on the _why_ and _what_ and short.

---

### **7 — Code Duplication & Reusability (DRY)**

-   **DRY-1 (MUST):** Follow the "Rule of Three." Do not abstract logic prematurely if it is only used twice, as the use cases might evolve differently. Once a block of code is needed a third time, extract it.
    
-   **DRY-2 (MUST):** If a new feature requires copying existing logic, pause the current implementation to refactor the existing code into a shared, reusable private method or injected service first and mention the operation before do it and ask for confirmation.
    
-   **DRY-3 (SHOULD):** Utilize C# Extension Methods (`public static class`) for common, pure-logic transformations on basic types (e.g., `StringExtensions`, `DateTimeExtensions`) instead of scattering identical logic across different services.
    
-   **DRY-4 (SHOULD NOT):** Duplicate business rules across different architectural layers (e.g., repeating validation logic in both the API controller and the Domain model). Keep domain logic centralized.
    
-   **DRY-5 (SHOULD):** When mapping between Entities and DTOs/Records, do not duplicate manual mapping code everywhere. Create dedicated, reusable mapping methods or utilize a mapping library if one is already established in the project.

---
<!-- ### **8 — Architecture & Layering (Strict Clean Architecture)**
 -->

## Remember Shortcuts

Remember the following shortcuts which the user may invoke at any time.

### QNEW

When I type "qnew", this means:
`Understand all BEST PRACTICES listed in here. Your code SHOULD ALWAYS follow these best practices.`

### QPLAN

When I type "qplan", this means:
`Analyze similar parts of the codebase and determine whether your plan: is consistent, introduces minimal changes, and reuses existing code.`

### QCODE

When I type "qcode", this means:
`Implement your plan.`

### QCHECK

When I type "qcheck", this means:
```
You are a SKEPTICAL senior software engineer. Perform this analysis for every MAJOR code change you introduced (skip minor changes):
1. checklist "Writing Methods Best Practices".
```

### QUX

When I type "qux", this means:
```
Imagine you are a human UX tester of the feature you implemented. 
Output a comprehensive list of scenarios you would test, sorted by highest priority.
```

### QGIT

When I type "qgit", this means:
```
Add all changes to staging and create a commit.

Follow this checklist for writing your commit message:
- MUST  use Conventional Commits format (e.g., `feat:`, `fix:`, `refactor:`).
- MUST NOT mention AI models (Gemini, Claude, Anthropic, Google) in the commit history.
  ```