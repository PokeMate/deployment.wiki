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