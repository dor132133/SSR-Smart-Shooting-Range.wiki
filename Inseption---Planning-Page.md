# Project Inception / Planning Page

### Process
Using Agile method, Scrum:<br/>
Seperating the development into iterations, in each iteration I'll going to develop one feature, test it and then send it to the client for feedback, using the feedback to synchronize the feature with the client's requirments.
Checking the product and ask the customer for each step of development, get his opinion and change the product as the expections.

### Initial Features List and Planning

Realization of the project's ultimate goals:
- Mechanical control of all shooting range hardware components: moving targets and sensors
- Accessible and dynamic management of the range.
- Documentation of assignment scenarios
- Issuing reports and tables of information

1. Establishing the project environment, which includes hardware and software components, according to the needs of the system, environmental constraints and economic constraints.
2. Selection of micro controllers, motors and sensors
3. Selection of appropriate communication protocols
4. Setting Up a Web Server
5. Establishing a database service
6. Developing a hybrid application for shooting range management


### Initial Goals
1. Comfortable GUI that easly can be used by everyone.
2. Usage that solve the difficult of managing and documenting warrior activities on an ongoing basis.
3. Create as realistic a experience as possible. 

### Risk Management

|   | Risk | Severity | Response |
|---|------|----------|----------|
| 1 | Wrong working plan design. | High | Clearly define goals, sub-goals and milestones placing.
| 2 | Project scope extends beyond project limits. | High | Reach complete understanding between client, project programmer and project Supervisor regarding expectations, abilities and project requirements.
| 3 | Working with new tools in an unfamiliar environment | Medium | Getting familiar with the software tools used for development by attending classes, hands down experience, and various tutorials. 
| 4 | Change requirements | Medium | The client changes its requirements in such a way that shifts the timetable of the project or defines the project as not meeting client's requirements.
| 5 | Incorrect system size assessment | High | Provide the main requirements by adjusting them to constraints.
| 6 | Communicating with the customer | Medium | The customer is busy and it can cause delay on development, if the product is as expected or not. the answers can be delayed and it will influence the whole project.
| 7 | Dependence on multiple hardware components | High | Interfacing between different hardware components and using many communication protocols increases the likelihood of communication falls.
| 8 | Too many errors during testing | Medium | Finding too many bugs during testing can delay the termination of the current iteration in such a way that can delay the termination of the project in time.
| 9 | Use new technology | High | As a result of the client reiquirements it been ask to create a realistic shooting range, which functions and responds to combat operations in the field while integrating a control system 
| 10 | Real Time reasponse | Medium |Control of mechanical and electronic components should reasponse in a short time.

<br/>

### Work Plan
|   | Misson | Description | Date |
|---|--------|-------------|------|
| 1 | Meeting with the client | Introduce meeting with the client, talking about the problem | 10.13.18
| 2 | Second Meeting with the client.|Solutions suggestions | 10.22.18
| 3 | Micro controllers, motors and sensors|Selection of mechanical and electrical components. | 11.01.18
| 4 | Hardware Control. | Mechanical control of all shooting range hardware components: moving targets and sensors | 11.11.18
| 5 | First design of project environment. | Includes hardware and software components, according to the needs of the system, environmental constraints and economic constraints. | 11.30.18
| 6 | Project architecture design | Primary project architecture design – according to client requirements | 12.06.18
| 7 | Software architecture design | Primary software architecture design – according to client requirements | 12.12.18
| 8 | Report #1 project proposal | Start working on project proposal | 12.20.18
| 9 | Setting up a web server | The main services integrator, RESTful - API | 12.21.18
| 10 | Database | Establishing a database service. | 12.25.18
| 11 | Web-server and DB integration | Create collection and insert documents to db using web server | 12.6.18 
| 12 | First ESP and Main server communication  | Configured the ESP to be able communicate external internet network.                                                              Mobile app. | 01.03.19
| 13 | Start mobile application components & pages | Start writing mobile application | 01.12.19
| 14 | Version 1.0 | Report #2, presentation and video | 01.20.19 End of semester


## Development
### Tools

1. Node-JS services platform programmed by javascript

2. Web-Server - RESTful-API service

3. MongoDB as database service

4. ESP - Mirco-controller programmed by c/c++

5. Angular2.5 workframe - Hybrid App programmed by TypeScript

### Version Control
We maintain our code using [GitHub](https://github.com/DavidDr90/Hadasa-Rehabilitation) system.

### Initial Architecture
![DeploymentDiagram1.0](https://user-images.githubusercontent.com/16168414/50044362-f3f64280-008a-11e9-975c-c27f14513171.png)

### Testing Strategy

1. Every developed step will be tested in automated unit testing scripts.
2. Write tests before writing the modules and check the modules with those tests.


