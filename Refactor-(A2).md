# Focused Refactor: Improving Maintainability in OneMed1a (vX.X.X)
This page documents a focused refactor of the OneMed1a backend aimed at improving maintainability, scalability, and onboarding efficiency.
The main focus was restructuring the backend repository to create a clearer, more standardised architecture.

## 1. Restructure backend repository 
Issue [#97](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/97)

### Problem
The original backend was fragmented, with related classes such as DTOs, responses, and controllers spread across nested folders. This made it difficult to locate files, trace dependencies, and maintain consistency across the codebase. The structure also deviated from typical Spring Boot conventions, making onboarding harder for new contributors.


### Changes
The repository was reorganised to follow a conventional layered architecture:
- Introduced high-level packages (controller, dto, mapper, model, repository, service) that clearly represent application layers.
- Grouped DTOs by domain (e.g., dto/media/books, dto/media/movies).
- Extracted mappers into a dedicated package for clarity.
- Unified naming conventions and reduced nesting.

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
### Outcome
The new structure makes the codebase easier to navigate and reason about. Controllers, DTOs, and services now live in predictable places, improving discoverability and reducing time spent searching for related classes. The flatter hierarchy also removes unnecessary folder depth and visual clutter.

### Example of Easier Code Changes
Previously, adding a new media type (e.g., Podcasts) required creating folders in multiple unrelated locations. Now, a developer can simply:
1. Create new DTOs in dto/media/podcast.
2. Add a PodcastController under controller.
3. Implement domain logic in service.PodcastService and persistence logic in repository.PodcastRepository.

This reduces the number of edits across the codebase and ensures a consistent design pattern for future extensions.

### Reflected Benefits in A2
Since this refactor was completed early in A2, the rest of the team could onboard quickly to the updated repository. The consistent structure made it clear where to add new functionality, and developers could work in parallel without conflicts.
When the User Review feature was added, the team reused the existing DTO and mapper layout, avoiding duplication and unnecessary reorganisation. Pull requests were smaller, reviews were faster, and integration across features was smoother.

### Overall Impact
The restructure has made the backend cleaner, more modular, and easier to maintain:
- Modularity: Each package has a clear purpose and scope.
- Consistency: Predictable naming and folder layout improve navigation.
- Scalability: New features can be added without altering unrelated parts.
- Onboarding: Developers can understand and extend the system faster.

This refactor established a solid foundation for later development in A2 and will continue to support maintainable growth in future iterations.