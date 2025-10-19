# A2 Mistakes 

### **Exposed API Keys Committed to the Repository**
The previous team committed API keys directly to the main branch, exposing sensitive credentials in the repository. This created serious security risks because anyone with access could potentially misuse these keys, leading to unauthorised access, data leaks, or service abuse. Proper secret management is crucial to avoid such vulnerabilities.

**Actions taken:**
- [x] Immediately removed exposed keys.
- [x] Updated `.gitignore` to exclude environment and secret files from version control.
- [x] Enhanced the PR template with a *“No secrets or .env files committed”* checklist item.

### **Refactoring Challenges and Lack of Team Handover**
At the start of Assignment 2, we encountered significant setup challenges due to limited communication with the previous team, lack of documentation, few code comments, and vague contribution instructions. As a result, we spent a considerable amount of time simply getting the codebase to a working state.

Furthermore, the project structure featured deeply nested folders and overlapping component responsibilities, making routing and component discovery confusing. This slowed our initial progress and resulted in duplicated effort and misaligned assumptions.

**Actions taken:**
- [x] Refactored folder structure to improve clarity and reduce redundancy.
- [x] Documented routing logic and key component responsibilities.
- [x] Improve onboarding notes for future contributors to ease transitions.

### **Bug Density and Feature Trade-offs**
Due to the complexity of the inherited codebase and the number of bugs we encountered, a large portion of our time was spent on debugging and stabilisation. This left less time for implementing new features or enhancements we had originally planned.

In hindsight, we underestimated the effort required to clean up and stabilise the project before building on top of it.

**Actions taken:**
- [x] Prioritised bug fixing over feature expansion.
- [x] Logged unresolved issues for future contributors.
- [x] Discussed the importance of technical debt awareness and early planning in team retrospectives.

### **Inadequate Test Coverage for New Features**
While implementing new functionality, we failed to pair it with corresponding unit or integration tests and follow the workflow from A1, increasing our risk of regressions and hidden bugs. The main reason for this was that the previous team's test suite was already failing all the cases, so we were primarily focused on updating them. Consequently, most of our time was spent on bug fixing rather than adding new tests.

**Actions taken:**
- [x] Focused on getting the existing tests to pass before adding new tests.
- [x] Refactored and updated the existing test suite to align with the current codebase.