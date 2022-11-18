Welcome to the MyPortfolio-BE-v2 wiki! 😊

So, as I've said in the README, this project is based on the **Microservices** architectural design.
I wanted to create it as a microservices project because of the many pros of this design. For example, even in the developing phase, I had to run, build and test only the specific module on which I was working on. And only at the end do some integration tests between all the microservices. This approach really speeds things up.
Of course, this is not the only reason. Every microservice can be built as a standalone application and so if I have to fix a bug and update the test environment or even the production, I can fix the error, build and deploy the single module instead of the whole project.

The microservices are:
* Api gateway: Based on spring cloud gateway library: Used as entry point for all the requests and LoadBalancer
* Eureka Server: I used Eureka to track all the microservices that are up and running and all the replicas of the docker containers
* Zipkin: It run as a Docker container and traces every request and responses between microservices, creating a visual map of how information have been send and received.
* Auth: The auth microservice manages the authentication using JWT. User registration and authentication are managed by this microservice that is based on spring security. It has a specific connection to a MySql DB where, through Spring Data Jpa Repositories, stores and retrieves data.
* Core: At the moment the main part of the project is managed in this microservice. In fact, I didn't create a specific microservice for each Entity but, for now, all the entities, controllers, services and repositories are in this microservice. More further in time, I'll probably divide some entities in a specific microservice in order to separate the project by aspects. This microservice too has, obviously, a DB connection to a different DB of Auth.