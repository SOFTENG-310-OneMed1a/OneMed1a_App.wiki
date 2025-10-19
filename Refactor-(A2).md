## Focused Refactor: Improving Maintainability in OneMed1a (vX.X.X)
This page outlines a focused refactor of the OneMed1a codebase, aimed at improving maintainability, scalability, and onboarding efficiency.

## What was changed:

### 1. Restructure backend repository [#97](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/97)
The original backend repository structure was fragmented, with DTOs and response classes spread across deeply nested packages. This made locating related files difficult and deviated from standard Java backend conventions. To improve maintainability, we reorganised the repository into clear, conventional layers (controller, dto, service, repository, etc.) and grouped DTOs by domain. This structure now reflects common Spring Boot best practices and provides a logical, predictable layout for future contributors. 

Our team benefited from this change during development as backend classes such as controllers became easy to locate, and navigating the repository required opening fewer nested folders and thus reduced visual clutter.

**Previous Structure (Simplified):**
```
backend
   |__ config
   |__ external/media
   |     |__ controller
   |     |__ responses
   |         |__ books / movies / music / tv
   |
   |__ service
   |__ media
   |     |__ controller / repository / service
   |
   |__ recommendation
   |     |__ service / controller / request
   |
   |__ search
         |__ controller

```
**Refactored Structure (Simplified):**

```
backend
   |__ config
   |__ controller
   |__ dto
   |     |__ media (books / movies / music / tv)
   |__ mapper
   |__ model
   |__ repository
   |__ security
   |__ service

```

### 2. Securing Configuration Files
Previously, sensitive API keys were committed to the repository. To improve security, `application.properties` was untracked and replaced with a `application.properties.example` template. Developers can now copy the example and fill in their local credentials. This change enhances security while maintaining developer accessibility as new contributors simply copy and fill out the example file with their local credentials. This ensures best practices in configuration management without compromising ease of setup.

### 3. Re-naming Files
File names were refactored to more clearly convey their purpose. For example, `ConditionalAppChrome.js` was renamed to `NavigationBar.js` ([PR #105](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/pull/105)), as shown in the screenshot below. Previously, new developers might not have immediately recognised that this file controlled the navigation UI. Renaming it improves clarity, makes the repository easier to navigate, and future-proofs the codebase by reducing cognitive overhead for anyone working with the project.

<img width="263" height="184" alt="image" src="https://github.com/user-attachments/assets/cbae8bec-9f06-41db-b823-c523fd7870de" />

### 4. Breaking down large files into smaller ones:
During the refactor, we observed that many component files were excessively large, often containing multiple components or functions. For example, `MediaGrid.js` previously included a nested `Card` component. To improve modularity, reusability, and reduce tight coupling, the `Card` component was moved into its own `Card.js` file. This separation makes the code easier to maintain and simplifies debugging, as issues can now be traced to a specific, focused component.

### 5. Refactor UI Components 
- The navigation bar was refactored (Issue [#77](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/77)), hides unnecessary elements on auth pages, modernises the UI, and improves maintainability by making the navigation bar more intuitive and easier to work with for future development.

### How Software Maintainability has been improved
These changes collectively make the codebase more organised, secure, and modular. The refactored backend structure allows developers to quickly locate and modify files, while clearer file names and smaller, focused components reduce complexity and improve reusability. Securing configuration files enforces best practices without hindering setup, and redesigned UI components enhance consistency and ease of maintenance. Overall, these improvements allow future developers to onboard easier, simplify debugging, and make future feature additions more predictable and less error-prone.
