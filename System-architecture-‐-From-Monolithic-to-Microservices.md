# Microservice architecture

## Introduction
Microservices architecture is an alternative to monolithic architecture, where the application is divided into smaller, independent services that communicate over a network. Each service typically handles a specific business function and can be developed, deployed, and scaled independently. 

## Key Characteristics
* Decoupled Components: Each service operates independently, with its own codebase and database.* Independent Deployment: Services can be updated and deployed independently without affecting the entire system.
* Horizontal Scaling: Scaling can be achieved by adding more instances of specific services.
* Technology Diversity: Teams can use different technologies for different services based on their requirements.

## Advantages over a Monolithic Architecture
* The complexity of a microservice application makes it increasingly easier to manage the system as the code base grows
* Is easier to scale, especially when their individual modules have conflicting resource requirements
* Is possible to scale individual components, you need to scale the whole application,
* Is easier to bring new developers on board, which is especially useful with rotating team members

## Why are we moving forward with Microservices?
For the past few sprints, some things have changed:
* The client has presented new requirements loosely couple with the old ones
* The client is showing increasingly more interest in using the app. Therefore, usage is growing
* Team has decided to move the frontend implementation for the pdf report service to a backend one
* Team members have rotated and now we count with a backend specialist with Microservices experience

Given that we notice that there are new loosely coupled functionalities with different expected usage and, now we work with a team member knowledgeable with Microservices, guiding the development of the project in this direction is possible and necessary.