# WEB App - functionalities 

## Opening:
Iteration 3 is about implements all app functionaliteis, integration with the main server and db, and launch SR session 
in real time.
"Fill the pages with SSR data"

## Goals:
- Components services
- Main server services integration
- Data Lists
- Map creation functionalities.
- Session in real time
 
## Iteration issues
| # | Issue |
|------|-----------|
| 1 | Writing all components services |
| 2 | Full REST API & DB integration services  |
| 3 | SSR data Lists & design |
| 4 | Map creation functionalities and design: map objects GUI & configurations |
| 5 | Launch session in real time: open websocket against the microcontroller |
| 6 | Improve the design |

## new session use-case
![Main app use case](https://user-images.githubusercontent.com/16168414/59978015-a847c700-95e0-11e9-91d6-65e6c147df27.png)
## DB integration use-case
![Main app use case](https://user-images.githubusercontent.com/16168414/59978016-a847c700-95e0-11e9-844a-8e76dd4d8b06.png)

## Related documentations
- Use cases of each feature are listed in our [SRS wiki page](https://github.com/DavidDr90/Lets-Talk/wiki/SRS).
- Class diagram and CRC cards of our data base can be found in our [SDS wiki page](https://github.com/DavidDr90/Lets-Talk/wiki/Software-Design-Specification).


## Retrospective:

#### Strengths in this iteration:
The meeting with the client was good. He liked the app's development so far and there were not many comments.
The tests came out good.

#### Inertia weaknesses:
Time estimation needs additional calculation. More detailed planning is needed to improve progress. That is, an accurate definition of the tasks, will facilitate understanding.


#### Regulatory Compliance:
REST-API was updated and improved according to the client requerments.

#### Product Status Now:
Manage to fully integrate with main server services.
Adding/updating/deleting collection's documents using the app.
Create and design new sessions map.
Launching SR sessions in real time. 

## Testing:
I was tested my code using manual testing. Depending on these tests, I changed and improved the code.
For example:
* Test the UI, pages, component and services to meet the requirements.
* Inserting, pulling and changing data on the database.
* Try sets wrong schema values.
* Try to queries with broken values.
* controlled connect and disconnect with main server and microcontroller.
* checks lists over the air updates.
* Test the gate way logic.
* Test full flow of adding new team, warrior's team and map creation with the added warrior.

## [Next Iteration - Full Flow & Reports ](https://github.com/dor132133/SSR-Smart-Shooting-Range/wiki/Iteration-4):
* Creation of sessions and warriors reports
* Full flow testing
* Finish all the issues.
* Fix all the bugs.
* Finish designing the app.

