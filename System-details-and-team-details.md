# System details and team details

- [System details and team details](#sprint-a)
- [Phase 1](#phase-1)
  - [Team Methodology](#team-methodology)
    - [Clarity \& Suitability](#clarity--suitability)
    - [Adaptability](#adaptability)
    - [Evaluation](#evaluation)
  - [Definition of Ready](#definition-of-ready)
  - [Definition of Ready Review Plan](#definition-of-ready-review-plan)
  - [Definition of Done](#definition-of-done)
  - [Definition of Done Review Plan](#definition-of-done-review-plan)
  - [Role Identification and Assignment](#role-identification-and-assignment)
- [Phase 2](#phase-2)
  - [Research on the project domain](#research-on-the-project-domain)
  - [Research on related works](#research-on-related-works)
    - [Parkable's Parking Management System](#parkables-parking-management-system)
    - [Wayleadr's Parking Management System](#wayleadrs-parking-management-system)
    - [AirGarage Solution](#airgarage-solution)
    - [Value Analysis](#value-analysis)
  - [Technologies](#technologies)
    - [Front-End](#front-end)
      - [React](#react)
      - [TypeScript](#typescript)
      - [Webpack](#webpack)
      - [Babel](#babel)
      - [Jest](#jest)
      - [Enzyme](#enzyme)
      - [React Testing Library](#react-testing-library)
      - [Node.js](#nodejs)
    - [Back-End](#back-end)
      - [Spring Boot](#spring-boot)
      - [SonarLint](#sonarlint)
      - [JUnit](#junit)
      - [Mockito](#mockito)
      - [Postgres](#postgres)
      - [RabbitMQ](#rabbitmq)
      - [Docker](#docker)
      - [Spring Cloud, Spring Security, Eureka](#spring-cloud-spring-security-eureka)
  - [Architectures](#architectures)
    - [Microservices](#microservices)
    - [Database per service](#database-per-service)
    - [API Gateway Pattern](#api-gateway-pattern)
    - [Publish/Subscribe Pattern](#publishsubscribe-pattern)
  - [Functional requirements (epics/features) and NFRs](#functional-requirements-epicsfeatures-and-nfrs)
    - [Epics](#epics)
    - [NFRs](#nfrs)
      - [Availability](#availability)
      - [Performance](#performance)
      - [Asynchronous Processing \& Communication](#asynchronous-processing--communication)
      - [Security](#security)
      - [Reliability](#reliability)
      - [Scalability](#scalability)
      - [DevOps \& CI/CD](#devops--cicd)
      - [Containerization](#containerization)
      - [Compliance \& Accessibility](#compliance--accessibility)
      - [Monitoring \& Analytics](#monitoring--analytics)
- [Phase 3](#phase-3)
  - [Functional Scope proposal](#functional-scope-proposal)
    - [Product Vision](#product-vision)
    - [Actors](#actors)
    - [User Personas](#user-personas)
      - [Persona Name: "Xavier"](#persona-name-xavier)
      - [Persona Name: "Marta"](#persona-name-marta)
      - [Persona Name: "Paulo"](#persona-name-paulo)
      - [Persona Name: "Ana"](#persona-name-ana)
    - [Persona Name: "Elisabete"](#persona-name-elisabete)
    - [General Workflow](#general-workflow)
  - [Domain Model](#domain-model)
  - [Implementation Model](#implementation-model)
  - [Prioritization scheme](#prioritization-scheme)
  - [Review Plan for Sprint 1](#review-plan-for-sprint-1)
    - [Review Objectives](#review-objectives)
    - [Sprint Demo](#sprint-demo)
    - [Review of Sprint Goals](#review-of-sprint-goals)
    - [Retrospective](#retrospective)
    - [Stakeholder Feedback](#stakeholder-feedback)
    - [Metrics and Performance Analysis](#metrics-and-performance-analysis)
    - [Action Items](#action-items)
  - [Operating Costs Estimation](#operating-costs-estimation)
    - [Initial System Development](#initial-system-development)
    - [Operational Expenses](#operational-expenses)
    - [Project Management and Quality Assurance](#project-management-and-quality-assurance)
    - [Documentation and Training](#documentation-and-training)
    - [Contingency and Miscellaneous Costs](#contingency-and-miscellaneous-costs)
    - [Legal and Compliance](#legal-and-compliance)
    - [Total Cost](#total-cost)
  - [Key Assumptions \& Dependencies \& Risk Management Plan](#key-assumptions--dependencies--risk-management-plan)
    - [Key Assumptions](#key-assumptions)
    - [Dependencies](#dependencies)
    - [Risk Management Plan](#risk-management-plan)
- [References](#references)

# Phase 1

## Team Methodology

The team will follow a Kanban & Agile methodology, intertwining the visual aid of Kanban with the iterative nature of Agile.
This harmonized method ensures clarity, adaptability, and provides a robust framework for ongoing evaluation and refinement.

### Clarity & Suitability

With Kanban's visual board, tasks are transparent and workflow statuses are clear to all team members. This transparency enhances the suitability for projects with fluctuating priorities and the need for continuous delivery. Agile methodology adds to this clarity with its well-defined sprints and roles, promoting a cohesive and collaborative environment.

This synergy is apt for projects requiring adaptability and for teams that thrive in a flexible, response-ready setting. It strikes a balance between minimal upfront planning and the ability to adjust to new information as a project unfolds.

### Adaptability

Kanban excels in adaptability, allowing for smooth incorporation of new tasks and prioritization shifts without overwhelming the team. The methodology's focus on work in progress helps the team to quickly adapt to change. Agile's sprint cycles complement this by offering a regular cadence for reassessment and course correction.

The integration of Kanban with Agile sprints ensures that the flexibility of the methodology does not detract from the team's focus or the timeliness of deliverables. Sprint planning and reviews become the moments where the team can assimilate new changes into their roadmap, maintaining momentum and direction.

### Evaluation

The evaluation and refinement of the Kanban & Agile methodology are carried out through a structured yet flexible plan that includes:

1. **Continuous Monitoring**: Utilize Kanban metrics such as lead and cycle times to monitor the workflow and identify bottlenecks or areas for improvement.

2. **Regular Retrospectives**: At the end of each Agile sprint, conduct retrospectives to reflect on both processes and outcomes. Use this time to gather feedback on what worked well and what did not.

3. **Feedback Loop**: Create a feedback loop where team members can communicate their observations and suggestions regarding the methodology.

4. **Data-Driven Decisions**: Make informed decisions to refine the methodology using both qualitative feedback from team members and quantitative data from project performance metrics.

5. **Iterative Improvement**: Apply changes to the methodology in small increments, evaluating the impact of each change in the subsequent sprint to ensure continuous improvement without disrupting the workflow.

6. **Knowledge Sharing Sessions**: Hold regular sessions to discuss any updates to Agile practices or Kanban usage to ensure all team members are up to speed and can contribute effectively to the methodology's evolution.

7. **Tool Assessment**: Periodically review the tools and systems supporting the Kanban & Agile processes to ensure they are still fit for purpose and make adjustments as needed.

By following this plan, the methodology becomes a living framework that evolves with the team and the project, ensuring alignment with project goals and team capacity.

## Definition of Ready

To check if a user story is ready, it should fulfil all the requirements in the next lists:

| I - Independent                                                     | Yes/No/NA |
|---------------------------------------------------------------------|-----------|
| Can it be worked on and completed without relying on other stories? |           |
| If there are dependencies, are they separated and refined?          |           |

| N - Negotiable                                                                                 | Yes/No/NA |
|------------------------------------------------------------------------------------------------|-----------|
| Was the story discussed and does the team fully understand what needs to be done?              |           |
| Are the acceptance criteria defined?                                                           |           |
| Is there a high-level technical solution in place and the team can start working on the story? |           |

| V - Valuable                                                        | Yes/No/NA |
|---------------------------------------------------------------------|-----------|
| Does the user story provide value to the end-users or stakeholders? |           |
| Does it align with the project goals and objectives?                |           |
| Does it follow the Who, What, Why format?                           |           |

| E - Estimable                                                                      | Yes/No/NA |
|------------------------------------------------------------------------------------|-----------|
| Can the development team estimate the effort and complexity of the user story?     |           |
| Are the requirements and acceptance criteria clear enough for accurate estimation? |           |

| S - Small                                                                           | Yes/No/NA |
|-------------------------------------------------------------------------------------|-----------|
| Is the user story small enough to be completed within a single iteration or sprint? |           |

| T - Testable                                                                                  | Yes/No/NA |
|-----------------------------------------------------------------------------------------------|-----------|
| Can the user story be tested to ensure that the desired outcome or functionality is achieved? |           |
| Are the acceptance criteria well-defined and specific enough to guide the testing process?    |           |

## Definition of Ready Review Plan

Evaluating the effectiveness of the Definition of Ready is crucial to ensure that it continues to meet the team's needs and supports efficient sprint planning and execution.
Here's the plan to review and refine the DoR at the end of a sprint:

**Step 1: Identify Stakeholders**
- Identify key stakeholders, including team members, Scrum Master, Product Owner, and any relevant subject-matter experts.

**Step 2: Collect Feedback**
- Gather feedback from the stakeholders involved in the sprint. This can be done through discussions, surveys, or individual feedback sessions.

**Step 3: Review the Existing DoR**
- Examine the current Definition of Ready, considering whether it met the team's needs and contributed to a successful sprint.

**Step 4: Assess the Criteria**
- Evaluate each criterion (I, N, V, E, S, T) in the existing DoR to determine whether it was beneficial and sufficient in ensuring that stories were ready for development.

**Step 5: Identify Strengths and Weaknesses**
- Determine the strengths and weaknesses of the current DoR. What worked well, and what needs improvement? Identify specific areas that may require adjustments.

**Step 6: Gather Additional Criteria (if needed)**
- Consider whether any new criteria should be added to the DoR based on the feedback and experiences of the team. New criteria should support better sprint planning and execution.

**Step 7: Remove Unnecessary Criteria (if needed)**
- Review whether any criteria from the existing DoR were rarely used or caused unnecessary delays. If so, consider removing them.

**Step 8: Update the DoR**
- Revise the Definition of Ready based on the feedback and adjustments identified in Steps 4–7. Ensure that the updated DoR is clear, concise, and reflects the team's needs and sprint goals.

**Step 9: Communicate Changes**
- Inform the team about the updated DoR and provide clear explanations for any changes or additions. It's crucial that everyone understands and supports the revised criteria.

**Step 10: Implement in the Next Sprint**
- Introduce the updated DoR in the next sprint and track its impact on sprint planning and execution. Continuously collect feedback during the sprint to assess its effectiveness.

**Step 11: Repeat the Process**
- Repeat this review and refinement process at the end of each sprint or as necessary to keep the DoR aligned with the evolving needs of the team and project.

**Step 12: Document the Process**
- Maintain a record of the changes made to the DoR and the reasoning behind each change. This documentation will help with future refinements and ensure consistency.

## Definition of Done

To check if a user story is done, it should fulfil all the requirements in the next lists

| Quality Assurance                                                   | Yes/No/NA |
|---------------------------------------------------------------------|-----------|
| All tests for the feature pass successfully                         |           |
| The product ensures it meets the requirements and user expectations |           |
| The feature doesn't cause regressions in existing functionality     |           |
| Code peer-reviewed                                                  |           |

| Functional Requirements                                                                             | Yes/No/NA |
|-----------------------------------------------------------------------------------------------------|-----------|
| It complies with all functional requirements established in the user story                          |           |
| A business analyst verified the compliance of the feature with business and functional requirements |           |

| Documentation                                   | Yes/No/NA |
|-------------------------------------------------|-----------|
| Complex logic is accompanied with documentation |           |
| User support information and wiki updated       |           |

| Security                                                          | Yes/No/NA |
|-------------------------------------------------------------------|-----------|
| All sensible information is protected against unauthorized access |           |
| Complies with legal and regulatory requirements                   |           |

| Performance                                                                               | Yes/No/NA |
|-------------------------------------------------------------------------------------------|-----------|
| The feature does not impact the overall performance of the application                    |           |
| Verify that the feature can handle increased data volumes without performance degradation |           |

| Compatibility                                                                                             | Yes/No/NA |
|-----------------------------------------------------------------------------------------------------------|-----------|
| Test the feature across various operating systems to ensure it functions correctly on different platforms |           |

| User Experience                                                         | Yes/No/NA |
|-------------------------------------------------------------------------|-----------|
| Ensure the feature complies with WCAG                                   |           |

| Integration/Deployment                                   | Yes/No/NA |
|----------------------------------------------------------|-----------|
| The feature integrates with all parts of the application |           |

## Definition of Done Review Plan

**Step 1: Identify Stakeholders**
- Identify key stakeholders, including team members, Scrum Master, Product Owner, quality assurance personnel, and any relevant subject-matter experts.

**Step 2: Collect Feedback**
- Gather feedback from the identified stakeholders who have been involved in the development and quality assurance processes. This feedback can be collected through discussions, surveys, or individual feedback sessions.

**Step 3: Review the Existing DoD**
- Examine the current Definition of Done (DoD) to determine its effectiveness in ensuring that user stories are completed with high quality.

**Step 4: Assess the Criteria**
Evaluate each criterion in the existing DoD. Consider whether each criterion contributed to maintaining the quality and completeness of the user stories.

**Step 5: Identify Strengths and Weaknesses**
- Determine the strengths and weaknesses of the current DoD. Identify what worked well and any areas that may need improvement.

**Step 6: Gather Additional Criteria (if needed)**
- Based on feedback and experiences of the team, consider whether any new criteria should be added to the DoD to better ensure quality and completeness.

**Step 7: Remove Unnecessary Criteria (if needed)**
- Review whether any criteria in the existing DoD were rarely useful or caused unnecessary delays in development. If necessary, consider removing such criteria.

**Step 8: Update the DoD**
- Revise the Definition of Done based on the feedback and adjustments identified in Steps 4–7. Ensure that the updated DoD is clear, concise, and aligns with the team's goals for maintaining quality and completeness.

**Step 9: Communicate Changes**
- Clearly communicate the updated DoD to the entire team, including the reasons for any changes or additions. Ensure that all team members understand and support the revised criteria.

**Step 10: Implement in the Next Sprint**
- Introduce the updated DoD in the next sprint and monitor its impact on maintaining quality. Collect feedback during the sprint to assess its effectiveness.

**Step 11: Repeat the Process**
- Regularly repeat this review and refinement process, ideally at the end of each sprint or as necessary, to keep the DoD in sync with the evolving needs of the team and project.

**Step 12: Document the Process**
- Maintain documentation that records all changes made to the DoD and the rationale behind each change. This documentation will help guide future refinements and ensure consistency.

## Role Identification and Assignment

**PM (Product Manager)** - Focuses on high-level project coordination and stakeholder communication(e.g. client), and can do somewhat the same work as the product owner.

**BA (Business Analyst)** - Collaborates with the Product Owner or the PM to refine and clarify user stories and requirements in the product backlog, they bridge the gap between business necessity and technical implementations by providing detailed information to the team.

**QA (Quality Assurance)** - Ensure that the product meets the required quality standards, they work with the developer team to define acceptance criteria for user stories and perform testing during and at the end of each Sprint.

**Dev (Development Team/Developers)** - Programmers, testers, etc. They estimate, plan, and deliver the work during Sprints and collaborate closely to achieve the Sprint goals.

| Role | ID       |
|------|----------|
| QA   | Daniel Carvalho|
| PM   | Ivo Castro|
| BA   | Ricardo Coelho|
| Dev  | All      |

# Phase 2

## Research on the project domain

After some research, a project was analyzed that had a domain model. This domain model will be later used to help us create a domain model for our project.

https://github.com/Krishn157/ParkingManagement

## Research on related works

In this section, some of the more important related works that were found are analyzed and discussed.

### Parkable's Parking Management System

Parkable's Parking Management System allows for the following **[1]**:

- Reserving parking spots ahead of time
- Facilitate the management and maximize the usage of the park
- Manage and monitor all kinds of parking including electric vehicles
- Payments through the application
- Manage and monetize the EV Chargers

### Wayleadr's Parking Management System

Wayleadr's Management System is designed for companies and their employees and has the following functionalities **[2]**:

- Tracking and communicating park capacity
- Automating allocation of parking spots
- Increase parking availability by up to 40%
- Manage and track the EV Chargers

### AirGarage Solution

AirGarage's Parking Management System has the following functionalities **[3]**:

- Dynamic pricing: by adjusting the prices based on the occupancy of the park (e.g., higher prices when the park is busier)
- Increased security through license plate recognition technology
- End-to-end park management
- Advertisement through AirGarage's partners
- Intelligence dashboard that provides real-time comprehensive data on the parking property performance.

### Value Analysis

In general, the project to develop will provide most if not all the functionalities observed in the above-related works, however, it would have some innovative ideas:

- The concept of PARKY coins.
- The concept of a monthly subscription

It could also possibly gain an edge over its competitors by:

- Internalization: Supporting Portuguese, English and Spanish.
- Supporting accessibility standards such as Web Content Accessibility Guidelines (WCAG).
- Adhering to current industry best practices regarding Security, particularly, two-factor authentication.
- Being architecturally sound and allowing for high scalability.

## Technologies

### Front-End

#### React

React is a JavaScript library for building user interfaces. It allows developers to create reusable UI components and efficiently manage the state of the application. React is widely used for creating single-page applications and dynamic web interfaces.

    - Component Reusability: React allows for the creation of reusable UI components, reducing development time and ensuring a consistent user interface.
    - Virtual DOM: React's virtual DOM provides efficient updates, improving performance by minimizing unnecessary re-rendering of components.

#### TypeScript

TypeScript is a statically typed superset of JavaScript. It brings static typing to JavaScript, which helps catch errors early in the development process and provides enhanced code quality and maintainability. TypeScript is particularly useful for large-scale applications.

    - Static Typing: TypeScript enforces static typing, catching errors during development and improving code quality and maintainability.
    - Editor Tooling: TypeScript integrates well with code editors, providing auto-completion, code navigation, and refactoring tools.

#### Webpack

Webpack is a module bundler for JavaScript applications. It takes modules with dependencies and generates static assets representing those modules. Developers use Webpack to bundle, manage assets, and optimize web applications, making them more efficient and faster.

    - Module Bundling: Webpack bundles JavaScript and other assets, reducing the number of HTTP requests and optimizing load times.
    - Code Splitting: Webpack supports code splitting, allowing for the lazy loading of parts of the application, reducing initial load times.

#### Babel

Babel is a JavaScript compiler that allows developers to write modern JavaScript code and transpile it into a format that is compatible with older web browsers. It's a crucial tool for ensuring cross-browser compatibility and using the latest language features.

    - ES6+ Compatibility: Babel transpiles modern JavaScript to be compatible with older browsers, ensuring cross-browser compatibility.
    - Plugin Ecosystem: Babel's rich ecosystem of plugins and presets allows developers to customize their build processes.

#### Jest

Jest is a JavaScript testing framework commonly used for unit and integration testing in React applications. It offers a simple and intuitive testing experience and is designed for ease of use and rapid test development.

    - Fast Test Execution: Jest is designed for speed, offering parallel test execution and optimized test runs.
    - Snapshot Testing: Jest simplifies UI component testing with snapshot testing, enabling easy visual regression testing.

#### Enzyme

Enzyme is a JavaScript testing utility for React. It provides a set of tools for testing React components, including rendering components, simulating user interactions, and makes assertions about component behavior.

    - Component Interaction: Enzyme provides tools for simulating user interactions with React components, facilitating comprehensive testing.
    - Component Shallow Rendering: Enzyme allows shallow rendering for isolating the component being tested.

#### React Testing Library

React Testing Library is a testing library for React applications. It encourages testing components in a way that mirrors user interactions, helping ensure that the application works as expected from the user's perspective.

    - User-Centric Testing: React Testing Library encourages testing from the user's perspective, ensuring that the application behaves as expected.
    - Accessibility Testing: It promotes accessible component testing, helping to identify and rectify accessibility issues.

#### Node.js

Node.js is a runtime environment for executing JavaScript on the server-side. It allows developers to build server applications, APIs, and real-time applications in JavaScript. Node.js is known for its event-driven, non-blocking I/O model, making it highly efficient.

    - Non-Blocking I/O: Node.js's event-driven, non-blocking I/O model enables highly efficient handling of a large number of concurrent connections.
    - Vast Ecosystem: Node.js has a vast ecosystem of packages and modules, making it easy to find and use libraries for various server-side tasks.

### Back-End

#### Spring Boot

Spring Boot is a Java-based framework designed to simplify the development of web applications and microservices. It provides a set of conventions, templates, and tools to get developers up and running quickly and efficiently with Java-based projects.

    - Rapid Development: Spring Boot simplifies configuration and setup, allowing for quick development and prototyping.
    - Microservices Support: It is well-suited for building microservices, providing a comprehensive framework for developing and managing them.

#### SonarLint

SonarLint is a code quality tool used for detecting and fixing code issues. It integrates with popular IDEs and checks code in real-time, helping developers maintain code quality, identify bugs, and adhere to best practices.

    - Real-Time Code Analysis: SonarLint integrates with IDEs and performs real-time code analysis, helping developers identify and fix issues as they code.
    - Code Quality Improvement: It contributes to improving code quality, maintainability, and adherence to coding standards.

#### JUnit

JUnit is a widely used testing framework for Java.
It enables developers to write and run unit tests to verify that individual parts of the application work as intended,
contributing to the reliability and stability of Java applications.

    - Unit Testing Framework: JUnit is a widely adopted framework for unit testing in Java, ensuring the reliability and correctness of code.
    - Integration with IDEs: JUnit integrates seamlessly with popular Java IDEs, making it easy for developers to write and run tests.

#### Mockito

Mockito is a Java framework for creating mock objects, which are used to simulate parts of the system during testing. It helps isolate and test components in a controlled environment by providing mock implementations of dependencies.

    - Flexible Mocking: Mockito provides a flexible and expressive API for creating mock objects and defining their behavior during tests.
    - Isolation for Testing: It helps isolate components during testing, making it easier to test individual units of code.

#### Postgres

Postgres, or PostgreSQL, is a powerful open-source relational database management system (RDBMS). It is known for its robustness, extensibility, and support for complex data types. Postgres is used for data storage and retrieval in applications of all sizes.

    - ACID Compliance: Postgres is known for its ACID (Atomicity, Consistency, Isolation, Durability) compliance, ensuring data integrity and reliability.
    - Extensibility: It supports a wide range of data types and offers extensibility through custom functions and operators.

#### RabbitMQ

RabbitMQ is a message broker software that facilitates asynchronous messaging and communication between distributed systems. It is commonly used to enable communication between microservices, ensuring reliable message delivery.

    - Asynchronous Communication: RabbitMQ facilitates asynchronous messaging, enabling scalable and responsive communication between components.
    - Reliability: It provides message durability and fault tolerance, ensuring messages are not lost in transit.

#### Docker

Docker is a containerization platform that allows developers to package applications and their dependencies into containers. Containers are portable, isolated environments that simplify application deployment and scaling.

    - Containerization: Docker containers encapsulate applications and dependencies, ensuring consistency and portability across different environments.
    - Resource Efficiency: Docker containers share the host OS kernel, leading to efficient resource usage and faster startup times.

#### Spring Cloud, Spring Security, Eureka

    - With this tecnologies, we can garantie service discovery, authentication and authorization, and load balancing.

## Architectures

### Microservices 

Microservices is a software development approach that breaks down complex applications into smaller, interconnected services, each responsible for a specific business function, aiming for agility, scalability, and easier maintenance of large applications.

    - Scalability and Flexibility: Microservices enable scalability by enabling independent scaling of individual services, enhancing resource allocation in dynamic environments with varying traffic patterns.
    - Improved Development and Maintenance: Microservices streamline software development, testing, and maintenance by allowing development teams to focus on their areas of expertise, reducing downtime and risk.

### Database per service 

"Database per service" is a database architecture pattern in microservices and service-oriented architectures (SOA), where each service has its own dedicated database, communicating through APIs or events.

    - Isolation and Independence: The "database per service" approach offers isolation, allowing development teams to make changes without affecting other services and reducing data contention and conflicts in shared databases.
    - Scalability and Performance Optimization: Dedicated databases per service enable independent optimization and scaling, allocating resources based on workload and service requirements, ensuring optimal performance without being constrained by other services' data operations.


###  API Gateway Pattern

The API Gateway pattern acts as an intermediary in microservice architecture, centralizing client-to-microservice communication. It offers a unified entry point for various functions like routing, load balancing, authentication, and caching, simplifying system management and enhancing scalability and performance.

    - Simplified Management: The API Gateway simplifies the management of complex microservices by centralizing concerns such as authentication and routing. This reduces overall complexity, streamlines development and maintenance, and ensures consistent security measures across the system.
    - Scalability and Performance: The API Gateway enhances system scalability and performance through load balancing and caching. It evenly distributes incoming traffic, optimizing resource utilization, and reducing the load on backend services, resulting in improved response times and a superior user experience.


### Publish/Subscribe Pattern

This messaging pattern enables decoupled communication in distributed systems. Message producers send data to a central broker, and subscribers selectively receive messages. It fosters flexibility and scalability, accommodating a wide range of use cases, from event-driven systems to real-time data processing.

    - Decoupled Communication: The Publish/Subscribe pattern enables decoupled communication, freeing components from needing to be aware of each other's specifics. This promotes system flexibility, simplifies component additions or removals, and facilitates system evolution and scalability.
    - Scalability and Flexibility: Publish/Subscribe systems are inherently scalable and flexible. They allow for the effortless introduction of new subscribers and message types, making them suitable for a wide range of scenarios, from event-driven architectures to real-time data processing, and providing adaptability in dynamic distributed systems.

## Functional requirements (epics/features) and NFRs

### Epics

Epic 1 - [Park Configuration (Bootstrapp)](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-96)

- Park Registration

Epic 2 - [Park Configuration (Configuration)](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-62?atlOrigin=eyJpIjoiYjQ5ZTM0OGZmNjg1NGRiMGFiOGRkZmE2YTk0NDYxMDkiLCJwIjoiaiJ9) 

- Configure the location of the park
- Configure the floors of the park
- Configure each spot type
- Configure each spot vehicle type

Epic 3 - [Manage Park Table Prices](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-63?atlOrigin=eyJpIjoiZmVmMDg1ZjkyMTEyNDA4YTg0NjE2YTM3NWQyN2M4MzciLCJwIjoiaiJ9) 

- Define time periods
- Stipulate thresholds
- Stipulate overnight fee

Epic 4 - [Park Management](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-64?atlOrigin=eyJpIjoiOGMyZGZjMWY2YmZjNGNmNjg4YmU2MTQzNjE2Mjc3ZGUiLCJwIjoiaiJ9) 

- Park ocuppancy update (user enters and leaves park)
- Temporarily Enable/Disable parking spots
- Assign park managers

Epic 5 - [Report and Analytics](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-65?atlOrigin=eyJpIjoiZjc4NWIxMTFiMjdjNDI5NGI0NGMzYjkxMzkyYmJlMmIiLCJwIjoiaiJ9) 

- Report and analytics on parking usage
- Report and analytics on wallet usage

Epic 6 - [Customer Management](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-66?atlOrigin=eyJpIjoiNDY1NjNkZWI1MWNlNDZiNGE4ODAzMzAwMTEyYmM2ZWMiLCJwIjoiaiJ9) 

- Assign PARKY coins to a user
- Bulk assign PARKY coins to users
- Show customers with outstanding payments
- Temporarily or permanently block a customer

Epic 7 - [Customer Ranking](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-67?atlOrigin=eyJpIjoiYmIwMGJjNTZmOTAwNGY5MzllOTNjMGRiYzdhOGRjZjkiLCJwIjoiaiJ9) 

- Rank customers based on park usage
- Rank customers based on outstanding debt

Epic 8 - [Customer Messaging](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-68?atlOrigin=eyJpIjoiYjIxNDhmZWZmNGExNDdiOTg1YWI3M2Y1NTVmZWFiZGUiLCJwIjoiaiJ9) 

- Message one customer
- Bulk message customers (e.g., to inform them of price table changes)

Epic 9 - [Parky Wallet Management](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-69?atlOrigin=eyJpIjoiNDZhZTYyNDRhYjg3NGFhZDg3MzZjNmY4OTIzMDgzYTIiLCJwIjoiaiJ9) 

- Define PARKY thresholds

Epic 10 - [Account Management](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-70?atlOrigin=eyJpIjoiNDllM2RiMjhjOWI3NDgxY2FlNzBmZWQzNmI1OWMxMTEiLCJwIjoiaiJ9) 

- Customer registration
- Add a new vehicle
- Manage payment method
- Personal data management
- Change Vehicle
- Cancel account

Epic 11 - [Mobile Application](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-71?atlOrigin=eyJpIjoiNmUyNWQwYjY4MTFkNGU0MzkzYzY3ZTAzYTZiM2JlNWMiLCJwIjoiaiJ9) 

- Check PARKY wallet
- Show outstanding payments
- View notifications
- Check the activity log
- Invite user

Epic 12 - [Nearby Parks](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-72?atlOrigin=eyJpIjoiODViNGJlMGQ5ZWJhNDMwZjhiY2JhNGRhNGExMTFlYWEiLCJwIjoiaiJ9) 

- List of nearby parks showing the number of available parking spots/occupancy level
- Integration of a Map with the list of nearby parks
- Suggestions of parking places based on current traffic and learned habits

Epic 13 - [Subscription Management](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-73?atlOrigin=eyJpIjoiMjEwMDA3NjdjOGZiNGMxMDk0ZGNiMzFjZjlkZDc0NTgiLCJwIjoiaiJ9) 

- Subscribe to a plan
- Change or cancel the plan

Epic 14 - [Park Barriers](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-74?atlOrigin=eyJpIjoiZTRiYWIyNjk5NzBmNDdmZGEyNWNiOTc2ODdiYTYyNzMiLCJwIjoiaiJ9) 

- Optical license plate reader (entrance)
- Optical license plate reader (exit)
- Display entrance message (Commercial messages, parking spots available)
- Display welcome message (personalized message)
- Display an exit message (cost, personalized message)

Epic 15 - [Park20 Website](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-75?atlOrigin=eyJpIjoiODRlZGQzNjZmOTQyNDYxMzhhZDJhNTljZTJiMTIzYjYiLCJwIjoiaiJ9) 

- Landing page with commercial info
- App download links

Epic 16 - [Payment Management](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-76?atlOrigin=eyJpIjoiM2VkODM2YWMxN2I3NDY4Y2EyY2MwZWM4MWNiYjZkMmEiLCJwIjoiaiJ9) 

- Calculate payment
- Making a payment

Epic 17 - [Live view park occupancy](https://labdsoft-1190912-1190490-1191045-1191446.atlassian.net/browse/LAB-89?atlOrigin=eyJpIjoiYWIxMTU4YjBjM2ZhNDkzMDg5NjA3ZDQ2ZDVlZmNhZDEiLCJwIjoiaiJ9)

- Live view of parks' occupancy level (User)
- Live view of parks' occupancy level (managers)

### NFRs

#### Availability

1. **System Uptime:** The system shall ensure 99.9% uptime to maintain 24/7 availability, accommodating cloud redundancy and failover strategies.
2. **Maintenance Window:** Scheduled maintenance windows shall be communicated to users at least 48 hours in advance and shall occur during low-usage hours as identified by analytics.

#### Performance

3. **Concurrent Users:** The system shall support at least 100 concurrent users without degradation of performance, with scalability to allow for peak times as identified by usage patterns.
4. **Response Time:** The system shall ensure that the response time for user interactions is less than 2 seconds under typical load conditions.

#### Asynchronous Processing & Communication

5. **Message Queuing:** The system shall use RabbitMQ for handling asynchronous tasks and inter-service communication to ensure reliability and decoupling of services.
6. **Message Processing:** The system shall be capable of processing messages with an average latency of less than 5 seconds under a typical load.

#### Security

7. **Data Protection:** All sensitive user data shall be encrypted at rest and in transit using industry-standard encryption techniques.
8. **Authentication & Authorization:** The system shall implement an API Gateway to manage authentication and authorization processes, including support for two-factor authentication.
9. **Compliance:** The system shall comply with GDPR and other relevant data protection and privacy laws.

#### Reliability

10. **Disaster Recovery:** The system shall have a disaster recovery plan, including regular backups and a strategy to restore service in case of a major outage.
11. **Error Handling:** The system shall have robust error handling and logging mechanisms, ensuring that any failure within one service does not cascade to other services.

#### Scalability

12. **Load Balancing:** The system shall use a load balancer to distribute requests efficiently across multiple instances of the application.
13. **Resource Optimization:** The system shall automatically scale resources up or down based on real-time demand to ensure cost-effective operations.

#### DevOps & CI/CD

14. **Continuous Integration:** The system shall employ a CI/CD pipeline for automized testing and deployment, ensuring new code changes are reliably integrated and delivered to production.
15. **Monitoring & Alerts:** The CI/CD pipeline shall include monitoring tools to track the health of the application, with alerts for critical issues affecting performance or availability.

#### Containerization

16. **Docker Utilization:** The system shall use Docker for containerization to ensure consistent, scalable, and isolated environments for deployment across different infrastructures.

#### Compliance & Accessibility

17. **WCAG Compliance:** The system shall comply with the Web Content Accessibility Guidelines (WCAG) to ensure that the application is accessible to all users, including those with disabilities.
18. **Multilingual Support:** The system shall offer multilingual support to cater to an international audience, with the ability to add additional languages as needed.

#### Monitoring & Analytics

19. **System Monitoring:** Real-time system monitoring shall be in place for performance, errors, and usage patterns to facilitate proactive maintenance and optimization.
20. **Usage Analytics:** The system shall collect and analyze usage data for continuous improvement of user experience and system features.

# Phase 3

## Functional Scope proposal

### Product Vision

Park20's Park Management System is a pioneering digital solution engineered for simplicity and personalization in parking.
This system is designed for Park20's registered users who seek an effortless parking experience.
It promises to deliver a swift, ticketless entry and exit, real-time parking availability updates, and personalized guidance through a user-friendly interface.
With its multilingual support, it caters to a global community, while its adherence to WCAG standards affirms our commitment to inclusivity.
The integration of advanced security features, like two-factor authentication, ensures user confidence and protection.
Aligned with strategic business goals, the system aims to drive operational efficiency, enhance customer satisfaction, and support sustainable urban mobility.
It embodies our dedication to innovation, customer care, and creates a greener, more accessible parking future.

### Actors

**Park Supervisor:**

- Manages the configuration and operation of the parking facilities.
- Manages park managers.
- Monitors and analyzes parking usage data.
- Manages the PARKY wallet system.
- Analyzes wallet-related data.

**Park Manager:**

- Monitors and analyzes parking usage data.
- Sets thresholds for PARKY coin distribution.

**Park Customer:**

- Use the mobile application to find and access parking spots.
- Manages personal data, vehicles, and payments.
- Interacts with the parking facilities.
 
**Customer Manager:**

- Deals with customer-related issues, payments, messages and reports.
- Manages customer accounts, including blocking or ranking customers.

**Comercial Director:**

- Assigns parky coins on register.
- Bulk assigns PARKY coins to users.


### User Personas

#### Persona Name: "Xavier"

**Demographics**

- Age: 35
- Occupation: Environmental Advocate
- Location: Lisbon, Portugal
- Languages: Portuguese (Primary), English (Proficient)
  
**Background**

Xavier is a passionate environmental advocate based in Lisbon, Portugal. He is deeply committed to sustainability and green living and often actively engages with organizations and businesses that share his values. In his free time, Xavier enjoys exploring the natural beauty of Lisbon and participating in environmental conservation activities.

**Goals**

- Support and promote environmentally responsible practices, including sustainable transportation and parking options.
- Find and use parking spots that offer electric vehicle charging stations to align with his commitment to eco-friendly mobility.
- Advocate for and encourage businesses to adopt eco-conscious initiatives.
- Earn PARKY coins to offset parking costs and support businesses that prioritize sustainability.

**Challenges/Pain Points**

- Difficulty in finding dedicated electric vehicle charge spots, especially during peak hours.
- Balancing personal and professional commitments to promote eco-friendly practices.
- Wanting to have a positive impact on the environment while managing his day-to-day responsibilities.
- The need to find parking solutions that align with his values and sustainability goals.

**Behaviors**

- Regularly uses apps and platforms to find electric vehicle charging stations and eco-conscious parking options.
- Actively supports businesses and organizations that embrace sustainability practices and communicates his preferences with friends and followers on social media.
- Values personalized and eco-conscious customer experiences, favoring businesses that share his values.
- Actively accumulates PARKY coins through eco-conscious parking choices and referrals to like-minded individuals.

**Preferred Features**

- A mobile app offers a live view of parking facilities, showing the availability of electric vehicle charging spots.
- Integration with sustainability initiatives, such as offering incentives for using electric vehicle charging stations or eco-friendly parking practices.
- Monthly subscription options for regular parking needs.

#### Persona Name: "Marta"

**Demographics**

- Age: 45
- Occupation: Park Manager
- Lives: Porto, Portugal
- Languages: Portuguese (Primary), English (Basic)

**Background** 

Marta is a dedicated Park Manager responsible for overseeing the daily operations of a parking facility in Porto. She has a background in business management and takes pride in ensuring the parking facility runs efficiently and provides an excellent customer experience. She lives close to her workplace and enjoys outdoor activities in her free time.

**Goals**

- Manage the parking facility efficiently and keep it well-maintained.
- Ensure a seamless experience for park users, addressing any issues promptly.
- Maximize the facility's revenue while maintaining fair pricing.

**Challenges/Pain Points**

- Handling peak traffic and occupancy during special events or holidays.
- Balancing the need for revenue with the desire to provide an excellent customer experience.
- Ensuring the security and safety of the parking facility.

**Behaviors**

- Regularly inspects the parking facility for maintenance and cleanliness.
- Uses the Park Management System to monitor occupancy and revenue.
- Attend industry conferences and webinars to stay informed.

**Preferred Features**

- Real-time occupancy and revenue reporting.
- Mobile app for Park Managers to access facility data and respond to customer inquiries.
- Security features such as two-factor authentication for access.
- Integration with industry best practices for efficient facility management.

#### Persona Name: "Paulo"

**Demographics**

- Age: 38
- Occupation: Park Supervisor
- Lives: Lisbon, Portugal
- Languages: Portuguese (Primary), English (Fluent)

**Background**

Paulo is an experienced Parking Facility Supervisor with a strong background in logistics and operations management. He is responsible for overseeing multiple parking facilities in Lisbon and ensuring they run smoothly. In his free time, he enjoys traveling and exploring new places.

**Goals**

- Efficiently manage and coordinate multiple parking facilities.
- Ensure compliance with industry standards, security measures, and accessibility guidelines.
- Foster is a positive and motivated team of park managers and staff.

**Challenges/Pain Points**

- Coordinating staff schedules and tasks to handle high traffic times.
- Managing a diverse park management team with different skill levels and experiences.
- Staying updated on the latest industry trends and technologies.

**Behaviors**

- Utilizes technology and data analytics to monitor facility performance.
- Coordinates with park managers to address occupancy and staffing needs.
- Provides ongoing training and support to staff members.
- Attend industry conferences and workshops to stay informed.

**Preferred Features**

- Data analytics/reporting tools for multi-facility performance analysis.
- Mobile app for coordinating and managing the park managers.
- Access to industry best practices and security features for all facilities.

#### Persona Name: "Ana"

**Demographics**

- Age: 40
- Occupation: Customer Manager
- Location: Porto, Portugal
- Languages: Portuguese (Primary), English (Fluent)

**Background**

Ana is an experienced Customer Manager working for a parking management company in Porto. With a background in customer service and finance, she is responsible for handling a wide range of customer-related matters. Ana is passionate about delivering exceptional customer experiences and enjoys engaging with customers to address their concerns and provide support. In her free time, she loves exploring the vibrant city of Barcelona and trying out new restaurants.

**Goals**

- Provide outstanding customer service, addressing customer inquiries, complaints, and issues promptly and professionally.
- Ensure that customer accounts are managed efficiently, including tasks such as account blocking, unblocking, and - ranking customers based on their loyalty and behavior.
- Oversee the distribution of PARKY coins to customers.
- Promote a positive customer experience and loyalty to the parking management company.

**Challenges/Pain Points**

- Balancing the need to address customer issues promptly with the desire to maintain efficient operations.
- Handling complex customer inquiries and ensuring that customer accounts are managed accurately.
- Staying informed about company policies, customer behavior, and industry trends.

**Behaviors**

- Communicates regularly with customers, responding to inquiries and providing support.
- Use the Park Management System to manage customer accounts, including blocking or unblocking access as necessary.
- Monitors customer behavior and engagement.
- Actively encourages customers to refer friends and colleagues.

**Preferred Features**

- Access to a comprehensive customer database for efficient account management.
- Tools for tracking customer engagement, including ranking features.
- Integration with the PARKY rewards system for bulk coin assignments.
- Notification and messaging features for staying in touch with customers and addressing their needs.

### Persona Name: "Elisabete"

**Demographics**

- Age: 42
- Occupation: Environmental Consultant
- Location: Coimbra, Portugal
- Languages: Portuguese (Primary), English (Proficient)

**Background**

Elisabete is a dedicated environmental consultant residing in Coimbra, Portugal. Due to a movement impairment, she relies on a wheelchair for mobility. Despite the challenges she faces, Elisabete is determined to lead an active and purposeful life, advocating for accessibility and inclusivity in various aspects of society. In her free time, she enjoys reading, participating in online forums, and engaging in discussions about accessibility and environmental sustainability.

**Goals**

- Advocate for increased accessibility in public spaces, including parking facilities.
- Find parking spots with designated accessible spaces and amenities to facilitate her mobility.
- Support businesses and organizations that prioritize inclusivity and sustainability.
- Earn PARKY coins to contribute to accessibility initiatives and promote their adoption in public spaces.

**Challenges/Pain Points**

- Difficulty in finding accessible parking spaces, especially during peak hours.
- Navigating through parking facilities with inadequate accessibility features.
- Balancing professional commitments with the need for accessible and convenient parking solutions.
- Limited options for eco-friendly transportation that accommodates her mobility needs.

**Behaviors**

- Actively uses apps and platforms to find accessible parking spaces with proper amenities.
- Advocates for accessible and inclusive practices, sharing experiences on social media.
- Values businesses that prioritize accessibility and sustainability, promoting them within her network.
- Accumulates PARKY coins through referrals to encourage others to adopt accessible and sustainable practices.

**Preferred Features**

- A mobile app offering real-time updates on accessible parking spaces, including details on amenities.
- Integration with accessibility initiatives, providing incentives for businesses offering improved accessibility.
- Accessibility-focused features in the monthly subscription options for regular parking needs.
- Personalized customer support with a focus on addressing accessibility-related concerns.

### General Workflow

![WORKFLOW.drawio.png](https://bitbucket.org/repo/y7r7jKk/images/1384382706-WORKFLOW.drawio.png)

Initial Phase:

- Users can search for nearby parks using the mobile application, as requested in the RFP's High-Level Requirements.

At the Park Entrance:

- The optical license plate reader scans the user's license plate, and the system verifies if this license plate is registered.
- If the license plate is registered, the system records the entrance time (for payment, metrics, and user experience purposes), displays a welcoming message, and opens the barrier.
- If the license plate is not registered, the system will provide a QR code to direct the user to a landing page where they will be invited to download the mobile app and proceed with the vehicle registration. After the registration, the user will assign parky coins, providing the user experience requested by the Client.

During the Park:

- After the user enters the park, the system updates the park's occupancy. Per the RFP and Client meetings, this task allows meeting requirements like live updating the park's occupancy, analytics on park usage, and user experience. It also informs incoming users about the park's occupancy through the app.

Exit Process:

- When the user returns to their car and proceeds to exit, the system will once again read the license plate, record the exit time, display an exit message with the parking fee, and open the barrier.
- The system once again updates the park's occupancy. As discussed with the Client, the park intends to provide a seamless exit experience, so the payment is processed after the user leaves the park.

Post-Parking:

- After the user exits the park, an attempt to debit is made.
- If the payment is successful, the system will calculate how many "Parky Coins" to assign to the user. Send a notification to the mobile app including a summary of their most recent park experience, the number of "Parky Coins" they accumulated, and serve as access to the activity log.
- If the payment is not successful, the system will send a notification to customer management and to the user's mobile app, informing the user that they have outstanding payments and requesting them to update their payment method.
- A report is created and made available for customer management to offer the best user experience possible.

These tasks align with the RFP's High-Level Requirements and the Client's vision for the user experience they wish to provide to their customers.

## Domain Model

![Domain Model](./Domain%20Model/DomainModel.png "Domain Model")

## Implementation Model

![Implementation_Model](./Implementation%20Model/Implementation_Model.png "Implementation_Model")

## Prioritization scheme 

| Value | MoSCoW        |
|-------|---------------|
| 1     | Must have     |
| 2     | Should have   |
| 3     | Could have    |
| 4     | Will not have |

## Review Plan for Sprint 1


### Review Objectives

- Demonstration of completed user stories or tasks.
- Assessment of what went well and what could be improved.
- Discussion of any obstacles or challenges faced.
- Updates on key metrics and performance indicators.
- Feedback and input from stakeholders.

### Sprint Demo
- As part of the Sprint Review ceremony, the development team should provide a live demonstration of the completed work. This can include showcasing working software, features, or functionalities developed during the sprint.

### Review of Sprint Goals
- Evaluate, within the Sprint Review ceremony, the extent to which the sprint goals were met. Discuss whether the team delivered what was initially planned and any variations or scope changes that occurred.

### Retrospective
- Conduct the Sprint Retrospective as part of the ceremony to reflect on what went well during the sprint and what could be improved. Encourage team members to share their thoughts and suggestions for process enhancements.

### Stakeholder Feedback
- Invite stakeholders to provide feedback during the Sprint Review ceremony on the delivered work. Collect their insights and expectations for the upcoming sprint.

### Metrics and Performance Analysis
- Within the Sprint Review ceremony, analyze key performance metrics, such as velocity, burn-down charts, and other relevant data, to assess the team's productivity and sprint progress.

### Action Items
- Summarize the discussion during the Sprint Review ceremony and create a list of actionable items or tasks to address issues, make improvements, and set goals for the next sprint.


## Operating Costs Estimation

### Initial System Development

This will involve the core development of the Park Management System, including backend servers, databases, web services, and mobile applications. This is the most significant portion of the cost.
    
    - Backend Development: €150,000 - €250,000
    - Mobile Application (iOS and Android): €100,000 - €200,000
    - Frontend Web Development (Park20 Website): €30,000 - €50,000
    - Cloud Hosting and Infrastructure: €20,000 - €40,000
    - Security Implementation (including Two-Factor Authentication): €20,000 - €30,000
    - Development Tools and Licensing: €10,000 - €15,000

**Why?**

    - Backend Development: The backend is the heart of the system, responsible for managing data, user accounts, park configurations, and communication with other components. It involves complex logic and requires a substantial development effort.
    - Mobile Application: Developing mobile apps for both iOS and Android platforms is cost-intensive. These apps will need to provide user-friendly interfaces, seamless integration with the backend, and real-time features.
    - Frontend Web Development (Park20 Website): The website is the primary point of contact for potential customers. It needs to be professionally designed and developed to attract users and provide necessary information.
    - Cloud Hosting and Infrastructure: To ensure scalability and reliability, a cloud-based infrastructure is essential. This cost includes server hosting, database services, and other cloud-related expenses.
    - Security Implementation: Security is a top priority, especially in a system handling personal and financial information. The cost covers implementing encryption, two-factor authentication, and ongoing security monitoring.
    - Development Tools and Licensing: The development team will require various software tools, libraries, and licenses to build and maintain the system.

### Operational Expenses

These include ongoing cloud hosting, maintenance, and support costs.

    - Annual Operational Expenses: €50,000 - €100,000

**Why?**

    - This ongoing cost covers cloud hosting, maintenance, and support expenses, including server maintenance, software updates, and customer support. Operational expenses ensure that the system remains functional and secure after the initial development phase.

### Project Management and Quality Assurance

Budget for project management, testing, and quality assurance.

    - Project Management and QA: €40,000 - €60,000

**Why?**

    - Project management ensures that the development process runs smoothly, meets deadlines, and stays within budget. Quality assurance is critical for testing the system thoroughly to identify and fix any bugs or issues.

### Documentation and Training

Creation of user manuals, training materials, and training sessions for staff.

    - Documentation and Training: €20,000 - €30,000

**Why?**

    - Documentation and training costs include the creation of user manuals, guides, and materials for both end-users and park management staff. Training sessions are necessary to educate staff on how to use the system effectively.

### Contingency and Miscellaneous Costs

Allowance for unforeseen expenses and miscellaneous costs.

    - Contingency: €10,000 - €20,000

**Why?**

    - Unforeseen expenses can arise during the development process. Having a contingency budget allows for flexibility in addressing unexpected issues that may arise, ensuring the project can adapt to changing requirements or challenges.

### Legal and Compliance

Budget for legal consultations, licenses, and compliance with accessibility standards.

    - Legal and Compliance: €10,000 - €20,000

**Why?**

    - Legal and compliance costs cover legal consultations to ensure the system adheres to local and international regulations. Licensing and compliance with accessibility standards, such as the Web Content Accessibility Guidelines (WCAG), are essential to avoid legal issues and provide an inclusive user experience.

### Total Cost

| Cost                       |    €     |
|:---------------------------|:--------:|
| **Lower Bound Total Cost** | €360,000 |
| **Upper Bound Total Cost** | €575,000 |
| **Average Total Cost**     | €467,500 |

## Key Assumptions & Dependencies & Risk Management Plan

### Key Assumptions

- A1. Effective Communication: It is assumed that the system can effectively communicate with users through various channels, such as mobile notifications, email, and in-app messages. The effectiveness of these communication channels, including user responsiveness, is crucial.
- A2. Cloud Service Reliability: The project relies on cloud hosting and infrastructure. An assumption is that the selected cloud service provider will maintain a high level of uptime and reliability, with minimal service disruptions. Any outages or service degradation could impact the system's availability and performance.
- A3. User Behavior: The project assumes that users will behave as expected, such as providing accurate personal information and following park rules. Deviations from expected user behavior can impact revenue and operations.
- A4. Integration with Optical License Plate Readers: The system assumes successful integration with optical license plate readers at park entrances and exits. Any technical issues or limitations with these readers could affect the system's functionality.
- A5. Park Configuration and Management: The project assumes that the park configuration and management tasks will be effectively carried out by park managers. This includes configuring the location, floors, spot types, and vehicle types. Any issues or delays in these tasks can affect the system's functionality.
- A6. Internet Connectivity: Users will need reliable internet connectivity to use the mobile app and interact with the system. The success of real-time features, like occupancy updates and payments, depends on users having access to the internet.
- A7. Operational Costs: The estimated operational costs are based on certain assumptions about cloud hosting and infrastructure expenses. These costs may vary based on actual usage and resource demands.
- A8. Third-Party Integration: The project assumes successful integration with third-party services like mapping services for displaying nearby parks. Any issues with these integrations could impact project functionality.

### Dependencies

- D1. Message Queuing System: The system depends on RabbitMQ for handling asynchronous tasks and inter-service communication. Any issues with RabbitMQ could impact the reliability and performance of the system.
- D2. Docker for Containerization: The use of Docker for containerization is a key component for ensuring consistent, scalable, and isolated environments. The system's deployment and scalability depend on Docker functioning as intended.
- D3. Resource Scaling: The system's ability to scale resources up or down based on demand is a critical dependency for cost-effective operations. Effective resource scaling is dependent on accurate demand predictions and the availability of resources.
- D4. Web Content Accessibility Guidelines (WCAG) Compliance: Compliance with WCAG is a key dependency for ensuring accessibility to all users, including those with disabilities. Any deviations from these guidelines could result in legal and accessibility issues.
- D5. External Factors (e.g., Industry Trends): The project's success may depend on external factors, such as changes in industry standards, legal regulations, or user preferences. Staying informed and adapting to these external factors is essential.
- D6. Third-Party Services: The project relies on third-party services for various functions, such as payment processing and map integration. The system's functionality is dependent on the reliability and availability of these third-party services.
- D7. User Behavior: The project is dependent on user behavior as it relates to payment, use of the mobile application, and adherence to park rules. Understanding and predicting user behavior are critical for system performance and revenue generation.
- D8. Training: The successful adoption of the system by park managers and staff depends on the effectiveness of training materials and sessions. Inadequate training can lead to operational issues.
- D9. Data Sources: The project relies on data sources such as license plate recognition systems and user-provided data. The accuracy and availability of this data are dependencies.
- D10. Budget: The availability of budget is a significant dependency. The project's progress and success depend on the availability of financial resources to cover development, operational, and other costs.
- D11. Legal and Compliance Review: Compliance with legal and regulatory standards is a critical dependency. The project relies on legal consultations to ensure adherence to relevant laws and standards.
- D12. Cloud Service Reliability: The system relies on cloud hosting and infrastructure for scalability and reliability. Any disruptions or issues with the chosen cloud service provider could affect system availability.


### Risk Management Plan

**A1. Effective Communication:**

- Risk: Users may not respond to notifications or messages promptly, affecting real-time communication.
- Mitigation: Implement escalation procedures for unresponsive users. Provide clear communication guidelines and incentives for user responsiveness.
- Contingency: Use alternative communication channels and methods (e.g., SMS, phone calls) to reach unresponsive users.

**A2. Cloud Service Reliability:**

- Risk: Cloud service provider outages or disruptions may impact system availability.
- Mitigation: Choose a reliable and reputable cloud service provider with a proven track record of uptime. Implement redundancy and failover strategies.
- Contingency: Prepare for temporary system unavailability by informing users in advance and ensuring that data is backed up and can be restored.

**A3. User Behavior:**

- Risk: Users may provide inaccurate information or violate park rules, affecting revenue and operations.
- Mitigation: Implement verification processes for user-provided information. Clearly communicate park rules and consequences for violations.
- Contingency: Develop dispute resolution procedures and customer support channels to address user issues and conflicts.

**A4. Integration with Optical License Plate Readers:**:

- Risk: Technical issues or limitations with license plate readers could disrupt the system's functionality.
- Mitigation: Conduct thorough testing and integration with license plate readers before deployment. Establish backup methods for license plate recognition.
- Contingency: Implement manual entry options for users (e.g., enter the license plate number aswell as verification id) if the license plate recognition system fails.

**A5. Park Configuration and Management:**

- Risk: Delays or errors in park configuration and management tasks by park managers may impact system functionality.
- Mitigation: Provide comprehensive training and support for park managers. Implement error-checking and validation mechanisms for configuration tasks.
- Contingency: Assign backup personnel to address critical configuration tasks in case of delays.

**A6. Internet Connectivity:**

- Risk: Users may face unreliable internet connectivity, impacting real-time features.
- Mitigation: Develop an offline mode for the mobile app to handle temporary internet disruptions. Encourage users to use the app in areas with stable connectivity.
- Contingency: Implement caching mechanisms to store data on the user's device temporarily when offline and sync with the server when online.

**A7. Operational Costs:**

- Risk: Actual operational costs may vary from initial estimates based on resource demands.
- Mitigation: Continuously monitor and optimize resource utilization to control operational costs. Implement cost-monitoring tools and alerts.
- Contingency: Prepare a financial reserve to cover unexpected operational cost increases.

**A8. Third-Party Integration:**

- Risk: Issues with third-party services like mapping services or payment processors may disrupt project functionality.
- Mitigation: Select reliable third-party providers with well-established track records. Monitor third-party service status and performance regularly.
- Contingency: Identify backup providers or alternative methods for essential third-party services in case of disruptions.

**D1. Message Queuing System:**

- Risk: Issues with RabbitMQ could impact system reliability and performance.
- Mitigation: Regularly monitor the health and performance of RabbitMQ. Implement redundancy and failover configurations.
- Contingency: Have a backup messaging system in place to handle critical tasks if RabbitMQ experiences prolonged issues.

**D2. Docker for Containerization:**

- Risk: Failures or issues with Docker could affect deployment and scalability.
- Mitigation: Thoroughly test Docker containerization and ensure that containers are well-documented. Have backup deployment mechanisms.
- Contingency: Implement automated container failover and a mechanism for switching to alternative containerization solutions if necessary.

**D3. Resource Scaling:**

- Risk: Inaccurate demand predictions or resource shortages could impact scalability.
- Mitigation: Continuously monitor resource usage and scale proactively based on real-time demand data. Implement resource optimization tools.
- Contingency: Prepare for resource shortages with predefined scaling procedures and communication plans for service degradation.

**D4. Web Content Accessibility Guidelines (WCAG) Compliance:**

- Risk: Deviations from WCAG compliance could lead to legal and accessibility issues.
- Mitigation: Regularly audit the system for WCAG compliance and employ accessibility testing tools. Engage accessibility experts for reviews.
- Contingency: Prepare to address accessibility issues promptly and communicate proactively with affected users.

**D5. External Factors (e.g., Industry Trends):**

- Risk: Changes in industry standards, legal regulations, or user preferences could impact project success.
- Mitigation: Stay informed about industry trends and emerging regulations. Maintain flexibility in system design and adaptability.
- Contingency: Develop a change management plan to accommodate unexpected regulatory or industry shifts.

**D6. Third-Party Services:**

- Risk: Dependence on third-party services for various functions may lead to disruptions.
- Mitigation: Regularly assess the performance and reliability of third-party services. Establish communication channels with service providers.
- Contingency: Have backup providers or alternative methods for mission-critical third-party services.

**D7. User Behavior:**

- Risk: User behavior related to payment, app usage, and rule adherence impacts system performance and revenue.
- Mitigation: Implement user education and incentive programs. Develop clear consequences for rule violations.
- Contingency: Create procedures for addressing user conflicts, disputes, and issues promptly.

**D8. Training:**

- Risk: Inadequate training for park managers and staff may lead to operational issues.
- Mitigation: Develop comprehensive training materials and conduct regular training sessions. Provide ongoing support and guidance.
- Contingency: Establish a resource pool of experienced staff to address operational issues during staff training.

**D9. Data Sources:**

- Risk: The accuracy and availability of data sources (e.g., license plate recognition) are dependencies.
- Mitigation: Monitor the performance of data sources and implement data quality checks. Establish communication with data source providers.
- Contingency: Implement backup data sources or manual entry options in case of data source disruptions.

**D10. Budget:**

- Risk: Availability of budget is a significant dependency for project progress and success.
- Mitigation: Develop a detailed budget plan with cost monitoring tools. Maintain regular financial reviews and reporting.
- Contingency: Prepare a contingency budget in case of unexpected financial constraints.

**D11. Legal and Compliance Review:**

- Risk: Legal compliance is critical for the project's success, and dependence on legal consultations is a key dependency.
- Mitigation: Regularly engage with legal experts to ensure ongoing compliance with relevant laws and standards. Implement clear communication with legal advisors.
- Contingency: Have legal advisors available for prompt responses to legal issues and challenges.

**D12. Cloud Service Reliability:**

- Risk: The system relies on cloud hosting and infrastructure, making disruptions a potential threat.
- Mitigation: Choose a reliable and reputable cloud service provider with a proven track record of uptime. Implement redundancy and failover strategies.
- Contingency: Prepare for temporary system unavailability by informing users in advance and ensuring that data is backed up and can be restored.























# References

**[1]** https://parkable.com/parking-management-system

**[2]** https://wayleadr.com

**[3]** https://www.airgarage.com