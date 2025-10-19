# Focused Refactor: Improving Maintainability in OneMed1a (vX.X.X)
This page outlines a focused refactor of the OneMed1a codebase, aimed at improving maintainability, scalability, and onboarding efficiency.

## Key Changes:

### 1. Restructure backend repository [#97](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/97)
The original backend repository structure was fragmented, with DTOs and response classes spread across deeply nested packages. This made locating related files difficult and deviated from standard Java backend conventions.To improve maintainability, we reorganised the repository into clear, conventional layers (controller, dto, service, repository, etc.) and grouped DTOs by domain. This structure now reflects common Spring Boot best practices and provides a logical, predictable layout for future contributors.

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
Refactored repository structure (Note: the graphic is simplified and does not reflect the whole repository)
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
   |     |__ LoginRequestDTO.java
   |     |__ SearchRequest.java
   |     |__ RecommendationRequest.java
   |     |__ media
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
   |     |     
   |     |     
   |__ mapper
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

### 2. Securing Configuration Files
Previously, sensitive API keys were committed to the repository. To address this, we untracked the application.properties file and introduced a new application.properties.example template. This change enhances security while maintaining developer accessibility as new contributors simply copy and fill out the example file with their local credentials. This ensures best practices in configuration management without compromising ease of setup.

### 5. Re-naming Files
File names were also refactored and renamed to be more clear on what they were doing. A good example of this is the navigation bar. It was originally named "ConditionalAppChrome.js." As a new developer it would be extremely difficult to recognise that this was the component responsible for navigation immediately without looking through the code. Thus to improve maintainability of the code base it was renamed to NavigationBar (as per PR [#105](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/pull/105)).

<img width="263" height="184" alt="image" src="https://github.com/user-attachments/assets/cbae8bec-9f06-41db-b823-c523fd7870de" />

### 5. Breaking down large files into smaller ones:
Throughout the refactor process, we noticed that many component files were very large as they involved multiple components or functions within them. For instance, MediaGrid.js was a component that previously contained a seperate component "Card." To improve modularity of the code-base and increase re-usability while decreasing tight coupling, I created a seperate component file Card.js. This ensured that when debugging, root cause could be more easily found.

### 4. Refactor and Redesign UI Components 
- Refactor Navigation Bar, Issue [#77](https://github.com/SOFTENG-310-OneMed1a/OneMed1a_App/issues/77): This refactor standardises the navigation bar, hides unnecessary elements on auth pages, modernises the UI, and improves maintainability by making the navigation bar more intuitive and easier to work with for future development.

## How Software Maintainability has been improved:

By refactoring the backend repository structure to be more clear, newer developers can easily navigate the repository, reducing onboarding time and ensuring that changes such as adding new APIs or expanding functionality can be done in a structured, predictable way.