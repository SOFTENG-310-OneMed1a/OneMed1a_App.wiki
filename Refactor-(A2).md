# Focused Refactor: Improving Maintainability in OneMed1a (vX.X.X)
This page outlines a focused refactor of the OneMed1a codebase, aimed at improving maintainability, scalability, and onboarding efficiency. We  focused on refactoring the backend part of the codebase, with two focus areas:


## 1. Restructure backend repository [#97](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/97)
### Problem
The original backend structure was fragmented and inconsistent, with related classes (DTOs, responses, and controllers) scattered across different nested packages. This caused confusion for new contributors, reduced code discoverability, and deviated from standard Java backend conventions.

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
Developers will benefit from this change during development as backend classes such as controllers became easy to locate, and navigating the repository required opening fewer nested folders and thus reduced visual clutter. 

### Example of Easier Code Changes
Previously, adding a new media type (e.g., Podcasts) required creating folders in multiple unrelated locations. Now, a developer can simply:
1. Create new DTOs in dto/media/podcast.
2. Add a PodcastController under controller.
3. Implement domain logic in service.PodcastService and persistence logic in repository.PodcastRepository.

This reduces the number of edits across the codebase and ensures a consistent design pattern for future extensions.

### Reflected Benefits in A2
During A2, the refactor allowed new feature teams to integrate their endpoints without having to create files across different folders. For instance, when adding the User Review endpoints, the team reused existing DTO and mapper patterns without having to restructure directories or duplicate logic. Pull requests became smaller and easier to review, directly improving collaboration efficiency.

## 2. Securing Configuration Files
### Problem
Sensitive API credentials were previously committed to version control through application.properties. This posed a significant security risk and complicated environment setup when multiple developers worked locally.

### Change
We:
- Removed the real application.properties from version control.
- Added .gitignore rules to prevent future tracking of secrets.
- Created a application.properties.example template containing placeholder keys and documentation for each configuration value.
- Developers now copy the example and fill in their own credentials, ensuring each local environment is properly configured without leaking secrets.

### Outcome
This change enforces secure configuration management while improving onboarding clarity. New developers can instantly see which environment variables are required and where to place them.

### Example of Easier Code Changes
Future integrations with external APIs can be safely added by simply adding a placeholder entries in the example file. The allows for the setup to be easily reproducible across all environments without exposing sensitive information in Git.

### Reflected Benefits in A2
When setting up backend-frontend integration for the Review Feature, developers could easily align their local configurations using the example file. This avoided configuration drift and reduced setup time during group testing.

## 3. Overall Impact on Maintainability
Together, these refactors have made the codebase cleaner, more consistent, and easier to work with.
1. Modularity: Each package now has a clear purpose, which makes it easier to understand and modify individual parts without affecting others.
2. Consistency: The new naming and folder structure follow a predictable pattern, so developers can quickly find what they need.
3. Security: Sensitive information is now stored safely using example configuration files instead of being committed to the repository.
4. Onboarding: New contributors can set up their environment and start contributing with minimal help from others.

These improvements were noticeable during later stages of A2. Code reviews and merges became smoother and debugging was more straightforward