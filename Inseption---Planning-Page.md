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
| 9 | Use new technology | High | As a result of the client reiquirements it been ask to create a realistic shooting range, which functions and responds to combat operations in the field while integrating a control system |
| 10 | Real Time reasponse | Medium |Control of mechanical and electronic components should reasponse in a short time.| 

<br/>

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


