# Introduction
This is a collection of the results gathered from various code analysis tools, which was implemented through 3rd party services or with Github actions in week 6-8.

## Container-scan results:
A branch called 'code-analysis/#149Address_feedback_from_various_code_analysis_tools' from [issue #149](https://github.com/DevelOpsITU/MiniTwit/issues/149) was created which uses the Github Action [Container-scan](https://github.com/Azure/container-scan). A result from this can be seen here: [[container-scan] minitwit-go-dev:latest](https://github.com/DevelOpsITU/MiniTwit/runs/5677102989) and in terminal output style [here](https://github.com/DevelOpsITU/MiniTwit/runs/5677061923?check_suite_focus=true).


## Running golint results:
When running the command `golint  ./... ` 10 different 'errors' appear. These can be found [here](https://github.com/DevelOpsITU/MiniTwit/actions/runs/2033908733). They are mostly Go specific stylistic 'errors' and are not that important to fix.

![image](https://user-images.githubusercontent.com/11947367/159932284-5463763b-0f03-404e-bcd2-e2a3061ee0ea.png)


## Shellcheck results:
When running spellcheck in the /scripts folder, the results can be seen [here](https://github.com/DevelOpsITU/MiniTwit/runs/5675300326?check_suite_focus=true), but are mostly about unused stmts, string handling and the error handling when using the cd cmd.

## Code climate results:
A list of 14 issues can be found [here](https://codeclimate.com/github/DevelOpsITU/MiniTwit/issues), but are mostly issues about code duplication, "Cognitive Complexity" and lines of code in a file. So code smell and duplication.

## Bettercodehub results:
Results can be found [here](https://bettercodehub.com/results/DevelOpsITU/MiniTwit/393f2bd323b2b6050adcd00fb84bf49151ef7079), which can also be seen on the picture below.
![image](https://user-images.githubusercontent.com/11947367/159934669-cf863d69-9e03-4e83-9d00-e10025804be1.png)

## SonarCloud Code Analysis results:
Results can be found [here](https://sonarcloud.io/project/overview?id=DevelOpsITU_MiniTwit) or [here](https://github.com/DevelOpsITU/MiniTwit/runs/5675468162), which again is about code smells, one "bug" in some HTML file and some test hardcoded passwords, which does not matter. They have a concept of "quality gate", which does some gatekeeping for quality control, where the following thresholds should not be exceeded.
![image](https://user-images.githubusercontent.com/11947367/159936818-1594b9b0-42be-461e-b055-d2a3a9eaa119.png)


