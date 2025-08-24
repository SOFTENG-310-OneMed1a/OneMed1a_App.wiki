## Mistakes / Lessons Learned

## Branches not created on forks
Some feature branches (External Media, Media Items, Media Collections) were created directly off the main repository instead of forks. This reduced isolation of changes and went against our intended workflow.

**Actions taken**
* Ensured all future feature branches are created on forks.
* Added clear branching/forking instructions to CONTRIBUTION.md.

## Commits not squashed
The External Media branch was merged without squashing commits, cluttering the repository history.

**Actions taken**
* Shared Git squash instructions with the team to ensure consistency.
* Added this to the CONTRIBUTION.md.

## Accidental commitment of API keys
At one point, we accidentally committed an API key in the application.properties file, creating a potential security risk.

**Actions taken**
* Did not rotate the key, since the assignment submission date had already passed, however these API keys are all free, and did not include the OpenAI API.
* Documented instructions for using application.properties files in CONTRIBUTION.md.
* However, for the OpenAI key, we made sure to check before every PR and commit that the file with the key was not being committed. 


## SonarQube setup delay
We forgot to set up SonarQube at the start of the project. As a result, some early commits were not analyzed and missed from the repository’s tracked metrics.

**Actions taken**
* Set up SonarQube later in the project to catch remaining issues.