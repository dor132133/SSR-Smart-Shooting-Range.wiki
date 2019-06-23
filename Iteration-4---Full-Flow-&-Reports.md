## Opening:
The iteration 4 is about focus on finishing the app. <br/>
After this iteration I will deliver the app to the client to test on a real SSR scenarions.

## Goals:
- Creation of sessions and warriors reports
- Full flow testing
- Finish all the issues.
- Fix all the bugs.
- Finish designing the app.
- Deploy the server services and the app to a private AWS account.
- Deliver the app to the client.



## Iteration issues
| # | Issues |
|------|-----------|
| 1 | Testing full flow scenarios use-cases |
| 2 | Reports creation |
| 3 | Clear and remove unnecessary & unused code lines |
| 4 | App and server services deployment |


## Related documentations
- Use cases of each feature are listed in our [SRS wiki page](https://github.com/dor132133/SSR-Smart-Shooting-Range/wiki/SRS---Specification-Software-Requirements).
- Class diagram and CRC cards of our data base can be found in our [SDS wiki page](https://github.com/dor132133/SSR-Smart-Shooting-Range/wiki/SRS---Specification-Software-Requirements).

## Retrospective:
#### Strengths in this iteration:
Focus on testing, finishing and a lot of synchronize work with the costumer, mainly about the final design.
Adding "real" data to DB and storage, before giving the product away.

#### Inertia weaknesses:
Since I had previous iteration we have some unfinished issues (tasks),  they required a new time estimation and some tasks planned this iteration needed to be postponed.

#### Regulatory Compliance:
Failure to meet the requirements to the end, there was a plan to connect all the pages but I got stuck in the connection, There is a risk of non-compliance, so from now on I will work in a more massive format until we achieve the desired results.

## Testing:
I will test the code using manual testing. Depending on these tests, I will change and improve the code.
For example:
* Add new warrior use-case
* Add new team use-case
* Create new trainning map use-case
* Launch new session use-case
* Reports validation
* AWS deployment, testing availability, reliability, durability 

### The sceens app
_**screenshots od the main screens of the application:**_

* home page

![sign up/in screen](https://user-images.githubusercontent.com/16168414/59965450-e5478700-9516-11e9-97b8-ad1e67f25a1a.png)

* sessions list page

![homePage screen](https://user-images.githubusercontent.com/16168414/59965453-e5e01d80-9516-11e9-8ca8-ee78edb2523a.png)
<br/>

* warriors list page

![content of category screen](https://user-images.githubusercontent.com/16168414/59965456-e678b400-9516-11e9-865a-648eacd705d9.png)

* add new warrior form

![add phrase screen](https://user-images.githubusercontent.com/16168414/59965451-e5478700-9516-11e9-9028-e23125ebd957.png)

* session final report

![add category page](https://user-images.githubusercontent.com/16168414/59965452-e5478700-9516-11e9-8f64-94b2ad1f1f2a.png)

* warrior report

![add category page](https://user-images.githubusercontent.com/16168414/59965457-e678b400-9516-11e9-8741-aa11b07bedae.png)


# Project Summery and Conclusions

### How is the system delivered to the customer
The customer, a shooting range company, recieved user id and password to be able to use the system.
All the system's services are deploy to AWS instances and accessible to the world using an API gateway, as already said only system id's will be able to reach the application. The app is a web application, which mean it's accessible from any device which have browser http client app such a PC, tablet and smartphones.


### Main lessons from the project
* The most important thing in the project is the division of labor. Planning the whole development process before start working is critical and affecting on many (if not all) of the project's components.
* An end to end project, writing by one person, I learned that it has to be form work combining Agile and Waterfall together all the way and be responsible of deciding task priorities.
* Along the developing processes, I dealt with the problem of lack of planning, and therefore, I had to make a some of unexpected changes on the way.


### Reflecting on the project

#### The Good:
* I found github as a very convenient tool to run a project on, from the beginning to the final product. The git and github platform is very powerful and helpful tool, its caused to work to be easier. at the beginning of the course I used git only as an backup tool. During the project I realize the power of branching and learned how to use features branch concepts as a way of controling and synchronizing my programming journey .<br/>

* I feel that I choose a good length for each iteration. At the beginning it was harder, but with the progress in the project it became easier. On average I can say that I sufficed to finish the tasks I intended for each iteration and that I found the score method to be extremely effective.
* I can say that all the values I decided on, at the beginning of the project, were kept. I stick and respect the plannes. When something didn't go as planned,  I was patient and tried to understand what is the reason for the delay.

#### The Bad:
* Since this is my first end2end programming system that also combine hardware devices, it was hard to integrate all parts and establish a full connections scenarios with different communication protocols.
* During the project I was exposed to several new technologies include: angular 2, arduino hardware platform and node.js framwork. Since I had no experience with these technologies, I had to put aside some time dedicated to understand the manner of using them and how to tie them together, and bring the project to its final completed state.<br/>
* App design, I'm not a graphic desinger and designning wasn't one of the project's requerments, but since a big part of the project is a controling app, it was important to work a bit on the UI and UX which found out very hard and long time consuming.
* Working with the client during the project I had suffered from misunderstanding and miscommunication with the client and the client requirements. It crucial to make sure that the client is know the scale of the project and that his requirements can be accomplish in the project time.

#### The Ugly (Conclusions):
Done so far - An end to end system, intergrating three units following specifics communication and data transfer scenarios. From now on the SR companies can follow all SR sessions and trainee records and accordingly build a personal trainning plannes with an appropriate and precise feedback reports. 

The integration of explore and learn the technologies while achieving the required goals is the main challenge. I learned to repeat the original design and validate it with the facts, each step of progress, tested. 
Not ones I failure to give proper time for some of the tasks that look small but are not.  Re-schedule the board tasks, and give priority dynamically, is very important. Another important conclusion is, inform the customer after each feature completion. Ensure his satisfaction within the current design requirements.

### Worked Well:
The Main goal was defined well, Each system unit role was clear. This fact helped the programming process goes relatively fast. The foundations of each unit were programmed well, which cause deal with the actualy requerment use-cases and reach the client interfaces matter, faster. 

### NOT Worked Well:
At the beginning the communication with the client was a little slow. It took time for the client to understand the development challenges and to adjust his requirements to reallity in time and resources. Also the client responds to emails and phone calls was slower. And even after I set with the client and decide on what I should do and how the app will be, the requests I asked from the client, like SR session scenarios details, did not immediately answered.


### What's Next?
As part of the client request my project is only the beginning of this app, the client will get all the necessary usage information and start using and feeling the system outputs in real scenarions. This is version #1 and I'm definitely knows as more as the system will be in use the requirments will change.

