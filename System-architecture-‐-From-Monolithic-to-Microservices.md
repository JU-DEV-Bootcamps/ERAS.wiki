# Microservice architecture

## Introduction
Microservices architecture is an alternative to monolithic architecture, where the application is divided into smaller, independent services that communicate over a network. Each service typically handles a specific business function and can be developed, deployed, and scaled independently. 

<img width="880" height="460" alt="68747470733a2f2f6d656469612e6c6963646e2e636f6d2f646d732f696d6167652f443444313241514861536e34424b4f473049412f61727469636c652d636f7665725f696d6167652d736872696e6b5f3630305f323030302f302f3137323130383737353833" src="https://github.com/user-attachments/assets/ffcd1f2f-3c0b-48d6-a171-a0dc6773573d" />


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