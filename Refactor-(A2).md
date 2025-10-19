This page details a focused refactor of the existing codebase in OneMed1a (INSERT VERSION NUMBER)

## Key Changes:

### Restructure backend repository [#97](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/97)
The original repository structure, prior to the refactor, was fragmented with DTOs and responses scattered across multiple nested packages, making it harder to find related classes and deviating from standard Java backend conventions. By consolidating code into clear, conventional layers (controller, dto, service, repository, etc.) and grouping DTOs by domain, the project is now more consistent, scalable, and easier to extend. This made the codebase much easier for our team to navigate and make backend changes. 

Previous Repository Structure:
```
backend
   |__ config
   |     |__ AppConfig.java
   |     |__ ExternalMediaConfig.java
   |     |__ SeedDataConfig.java
   |
   |__ external/media
   |     |__ controller
   |     |     |__ DataController.java
   |     |
   |     |__ responses
   |     |     |__ books
   |     |     |    |__ GoogleBooksResponse.java
   |     |     |    |__ GoogleBooksResponseDTO.java
   |     |     |    |__ ImageLinks.java
   |     |     |    |__ VolumeInfo.java
   |     |     |
   |     |     |__ movies
   |     |     |    |__ TmdbMovieResponse.java
   |     |     |    |__ TmdbMovieResponseDTO.java
   |     |     |
   |     |     |__ music
   |     |     |__ tv
   |
   |__ service
         |__ DataService.java
   |
   |__ media
   |     |__ MediaData.java
   |     |__ MediaDataController.java
   |     |__ MediaDataRepository.java
   |     |__ MediaDataService.java
   |
   |__ recommendation
   |     |__ OpenAIService.java
   |     |__ RecommendationController.java
   |     |__ RecommendationRequest.java
   |
   |__ search
         |__ controller
               |__ SearchController.java

```
Refactored repository structure (Note not all files have been included...)
backend
```
   |__ config
   |     |__ AppConfig.java
   |     |__ ExternalMediaConfig.java
   |     |__ SeedDataConfig.java
   |
   |__ controller
   |     |__ DataController.java
   |     |__ MediaDataController.java
   |     |__ RecommendationController.java
   |     |__ SearchController.java
   |
   |__ dto
   |     |__ GoogleBooksResponseDTO.java
   |     |__ TmdbMovieResponseDTO.java
   |     |__ RecommendationRequest.java
   |
   |__ mapper
   |     (mappers for DTO ↔ model conversions go here)
   |
   |__ model
   |     |__ MediaData.java
   |     |__ GoogleBooksResponse.java
   |     |__ TmdbMovieResponse.java
   |     |__ ImageLinks.java
   |     |__ VolumeInfo.java
   |
   |__ repository
   |     |__ MediaDataRepository.java
   |
   |__ security
   |     JwtTokenProvider.java
   |
   |__ service
         |__ DataService.java
         |__ MediaDataService.java
         |__ OpenAIService.java
```

### Refactor and Redesign UI Components 
- Refactor Navigation Bar, Issue [#77](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/77): This refactor standardises the navigation bar, hides unnecessary elements on auth pages, modernises the UI, and improves maintainability by making the navigation bar more intuitive and easier to work with for future development.

## How Software Maintainability has been improved:

By refactoring the backend repository structure to be more clear, newer developers can easily navigate the repository, reducing onboarding time and ensuring that changes such as adding new APIs or expanding functionality can be done in a structured, predictable way.