NOTE: 500 Words Max

### Restructure backend repository [#97](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/97)
The previous folder structure was fragmented, with DTOs and responses scattered across multiple nested packages, making it harder to find related classes and deviating from standard Java backend conventions. By consolidating code into clear, conventional layers (controller, dto, service, repository, etc.) and grouping DTOs by domain, the project is now more consistent, scalable, and easier to extend. This makes the codebase much easier for new and future developers to navigate, reducing onboarding time and ensuring that changes such as adding new APIs or expanding functionality can be done in a structured, predictable way.

### Refactor and Redesign UI Components 
- Refactor Navigation Bar, Issue [#77](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/77): This refactor standardises the navigation bar, hides unnecessary elements on auth pages, modernises the UI, and improves maintainability by making the navigation bar more intuitive and easier to work with for future development.
