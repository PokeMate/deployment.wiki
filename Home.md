# PokéMate Wiki
This application was built as part of the lecture Advanced Software Engineering at the University of Zurich.

## Goal of the Project
The goal of this project is to learn how to build a micro-service based application and how to collaborate in a team. Furthermore, several tools are introduced during the course and applied during the Project:
- Git for VC
- Github Actions for CI/CD
- Github Project for tracking issues and task assignment
- SonarQube for Quality Checks
- Swagger for documenting the RESTful APIs

The full task description can be found [here](https://pasqualesalza.github.io/uzh-ase-spring-2020/project_instructions.html).

## Goal of the Application - Crowd-Sourced Pokemon Generation
Or team decided to use the Pokemon dataset and build micro-services around it such that new Pokemons can generated with a new name and new image. The goal is to let users rate the generated images and names to improve  the neural networks. 

## Architecture

The follwing image illustrates how the containers a communicating with each other. Each of images is available on Dockerhub. Thus, there is no need to clone any other repositories.

![architecture](https://github.com/PokeMate/deployment/blob/master/documentation/images/pokemate-architecture.png?raw=true)

### name-generator
As the name suggests this micro-service is responsible for generating new Pokemon names. How this service is implemented and trained is explained in more in the [repo](https://github.com/PokeMate/name-generator) directly.

### image-generator
As the name suggests this micro-service is responsible for generating new Pokemon images. How this service is implemented and trained is explained in more in the [repo](https://github.com/PokeMate/image-generator) directly.

### frontend
The frontend is built with React and MaterialUI. How the repository looks and a demo is shown in the [repo](https://github.com/PokeMate/frontend).

### backend
The backend is a Spring Boot application and uses a MongoDB to persist the data. Detailed information can directly found in the [repo](https://github.com/PokeMate/backend).