# Project Inception / Planning Page

### Process
Using Agile method, Scrum:<br/>
Seperating the development into iterations, in each iteration I'll going to develop one feature, test it and then send it to the client for feedback, using the feedback to synchronize the feature with the client's requirments.
Checking the product and ask the customer for each step of development, get his opinion and change the product as the expections.

### Initial Features List and Planning

Realization of the project's ultimate goals:
- Control and control of the hardware in the firing range: moving targets and sensors
- Accessible and dynamic management of the range.
- Documentation of assignment scenarios
- Issuing reports and tables of information

1. Establishing the project environment, which includes hardware and software components, according to the needs of the system, environmental constraints and economic constraints.
2. Selectors, micro controllers, motors and sensors
3. Select appropriate communication protocols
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
| 1 | Lack of communication between team members. | Medium | Use both Face-to-Face meeting, WhatsApp group and online chat to communicate between the group members. Schedule at least three meeting to go over the products of each group member.
| 2 | Project scope extends beyond course limits. | High | Reach complete understanding between client, project team and course management regarding expectations, abilities and project requirements.
| 3 | Working with new tools in an unfamiliar environment | Medium | Getting familiar with the software tools used for development by attending classes, hands down experience, and various tutorials. 
| 4 | Change requirements | Medium | The client changes its requirements in such a way that shifts the timetable of the project or defines the project as not meeting client's requirements.
| 5 | Incorrect system size assessment | High | Because of lack of communication between team members and the client, The system might be more complex and bigger than we thought at first.
| 6 | Communicating with the customer | Medium | The customer is busy and it can cause delay on development, if the product is as expected or not. the answers can be delayed and it will influence the whole project.
| 7 | Incorrect estimates of response time | Medium  | Incorrect assessment of system response time due to low network performance. If the application will be too slow it will not be useful for the target audience.
| 8 | Too many errors during testing | Medium | Finding too many bugs during testing can delay the termination of the current iteration in such a way that can delay the termination of the project in time.
| 9 | Use new technology | High | As a result of the client reiquirements we need to create Text-to-Speech system, for now there is [almagu](https://www.almagu.com/) srevice that maybe we can use us |

<br/>

## Development
### Tools

1. Node-JS Cluster

2. Web-Service - RESTful-API 

3. MongoDB as database

4. ESP - Mirco-controller

5. Angular2 - Hybrid App

### Version Control
We maintain our code using [GitHub](https://github.com/DavidDr90/Hadasa-Rehabilitation) system.

### Initial Architecture
![DeploymentDiagram1.0](https://user-images.githubusercontent.com/16168414/50044362-f3f64280-008a-11e9-975c-c27f14513171.png)

### Testing Strategy

1. Every developed step will be tested in automated unit testing scripts.
2. Write tests before writing the modules and check the modules with those tests.


