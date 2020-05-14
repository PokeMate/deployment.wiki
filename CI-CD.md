The workflow for continues integration and deployment we use the following technology stack:
- Github Actions for triggering the build, tests, SonarQube
- SonarQube for static code analysis such as code coverage and code smells
- Dockerhub hosting docker images (can be triggered on specified settings depending on the branch or release from Github)
- Docker Compose to manage the micro-services
- (Potentially) Cloud provider such as AWS for hosting all the images


![cicd](https://github.com/PokeMate/deployment/blob/master/documentation/images/ci-cd.png?raw=true)