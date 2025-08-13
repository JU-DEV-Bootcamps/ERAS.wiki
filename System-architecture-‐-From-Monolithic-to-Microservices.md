# Microservice architecture

## Introduction
Microservices architecture is an alternative to monolithic architecture, where the application is divided into smaller, independent services that communicate over a network. Each service typically handles a specific business function and can be developed, deployed, and scaled independently. 

<img width="880" height="460" alt="68747470733a2f2f6d656469612e6c6963646e2e636f6d2f646d732f696d6167652f443444313241514861536e34424b4f473049412f61727469636c652d636f7665725f696d6167652d736872696e6b5f3630305f323030302f302f3137323130383737353833" src="https://github.com/user-attachments/assets/ffcd1f2f-3c0b-48d6-a171-a0dc6773573d" />


## Key Characteristics
* Decoupled Components: Each service operates independently, with its own codebase and database
* Independent Deployment: Services can be updated and deployed independently without affecting the entire system
* Horizontal Scaling: Scaling can be achieved by adding more instances of specific services
* Technology Diversity: Teams can use different technologies for different services based on their requirements

## Advantages over a Monolithic Architecture
* The complexity of a microservice application makes it increasingly easier to manage the system as the code base grows
* Is easier to scale, especially when their individual modules have conflicting resource requirements
* Is possible to scale individual components, you don't need to scale the whole application,
* Is easier to bring new developers on board, which is especially useful with rotating team members

## Why are we moving forward with Microservices?
For the past few sprints, some things have changed:
* The client has presented new requirements loosely coupled with the old ones
* The client is showing increasingly more interest in using the app, growing usage
* Team has decided to move the frontend implementation for the pdf report service to a backend one
* Team members have rotated and now we work with a backend specialist with experience in Microservices

Given that, we notice that there are new loosely coupled functionalities with different expected usage and, now we work with a team member knowledgeable with Microservices, guiding the development of the project in this direction is possible and necessary.

# Microservice in AWS
Migrating to microservices isn't a trivial task. We need to define a new architecture and for this, we'll need to make use of different services from Amazon.

## Architecture
<img width="987" height="565" alt="Highly-Available-API-EC2" src="https://github.com/user-attachments/assets/174035ea-7f23-43ec-9082-375a76d4423f" />

Each service will be allocated in a different EC2 instance. Since each instance represents a different virtual machine, they can be allocated in different Availability Zones, having different IPs.
Since user must be kept in the dark and not be disturbed with the changes, we need to add a component to redirect queries based on the service required.
That's where the API Gateway comes into play. All user queries will be directed to the API Gateway, with no possibility to contact the EC2 instance directly.

The API Gateway will check the query and decide to which instance redirect the query. We can also do other stuff, like apply throttling or marshalling to queries.

Then, the query will be delivered to the Network Load Balancer to finally being sent to the corresponding EC2 instance.

When the service finishes execution, the result will be returned through the same path and be finally being sent to the user through the API Gateway.

Given that all these nodes will share the same Virtual Private Cloud (VPC) outside user's reach, the only way to communicate for the user will be through the API Gateway.

# Current development state
<img width="auto" height="auto" alt="{EB7511DE-CF9C-4790-9353-AAA5B7107922}" src="https://github.com/user-attachments/assets/e787c13d-0c1c-46b8-a872-937f7c68723d" />

A test was implemented using Direct Public Integration. This means that different EC2 instances can be reached by the API Gateway *and the public internet*.
To access the API Gateway, queries must be made to the following address and with the following format:
  Address: <GATEWAY_ADDRESS>/<STAGE>/<ENDPOINT>

Currently, only the "test" stage is configured. So, for example:
* If we want to access the list of students on the first instance we need to query: https://946co3j3sd.execute-api.us-east-2.amazonaws.com/test/api/v1/students
* If we want to access the healthcheck on the second instance we need to query: https://946co3j3sd.execute-api.us-east-2.amazonaws.com/test/health

The next steps would be to set the different EC2 instances in a private network and having the API Gateway to be the only way to communicate.
For this, we're going to need an [AWS Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)

<img width="auto" height="auto" alt="{97D04E6B-0EFA-4B26-8C7A-4F434D0AC1E6}" src="https://github.com/user-attachments/assets/40cc8771-f637-4d42-bac0-4e4ffe5f1148" />

# Challenges
> Decoupled Components: Each service operates independently, with its own codebase and databaseff
> 
> Microservices are easier to scale, especially when their individual modules have conflicting resource requirements

Since we have services like characterization and PDF report generation who use the same data, a way to let these services scale independently is to add DB replicas, which are read-only copies of a DB instance which are asynchronously updated whenever there is a change on the original, which allows for reads and writes.
Normally, we would use this to balance queries, but we can restrain access to replicas for microservices to allow for independent scaling.

<img width="auto" height="auto" alt="read-replica" src="https://github.com/user-attachments/assets/07b58cb5-cdba-47b6-bae9-eabc9a315eef" />


# Resources
[AWS Docs](https://docs.aws.amazon.com/whitepapers/latest/microservices-on-aws/microservices.html)
[Youtube - Tutorial](https://www.youtube.com/watch?v=XhS2JbPg8jA)
