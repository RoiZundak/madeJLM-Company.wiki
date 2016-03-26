#Software Design Specification

This document serves us as a documentation, and a guideline to the implementation of our product, and supply a snapshot of the intended system from multiple points of view.    
We've taken into account the madeinJLM requirements and designed the system according to it (hopefully:smile: ) .

## Document Goals
* **Data Base** - The Db is a very important feature of our product, so we'll work on it after the server is up and running.
* **Web** - Build a simple Web application to show a view of our product.
* **Linkedin Connect** - We will learn to use Linkedin connection and interface.
* **SMTP Protocol Verification** - We will learn to use this protocol to send an email to the relevant  students.
* **Pull Data from DB** - Pull student CV from DB to our product. 
* **Push Data from Server** - Push Job title and filtering to DB.
* **Verification Engine** - Build an engine to Verify company users.

### Main Product Features & Capabilities

|   i   |**Main ability**  |**Description**             | **Risks**                            |         
| ----- | ------------ | ------------------------------ | ------------------------------------ | 
|1|Web application based on a private server using C-panel admin| Unexperienced Web App Programmers|Med|
|2|multiple companies support| Companies Low participation |Low|
|3|MadeinJLM Admin Login| Enabling access to madeinJLM admin to create company admins  |High|
|4|Company Admin Login  |Enabling access to admin company to create company users      |High|
|5|Company Users Login  |Enabling access to companies users                            |High|
|6|Filtering            | Simple company user can filter student by different qualities. can cause empty query  |Low|
|7|Linkedin Login       | Show Registered students                                     |Low|
|8|Sending an Email     | Sending mail to choosen students                             |Med|
|9|DB Access            | When needed to push/pull Data                                |Med|
|10|Security             | Access from outside to private information                   |High|
|11|Connection to madeinJLM-Student   |Syncoronization with the client side             |Med|
|12|Favorite Students  |Enable to save a special students after filtering              |Low|
 

## UML Diagrams

### Deployment Diagrams

### CRC - Class Diagrams

### Behaviour : Sequence Diagrams

### Persistence

### Non-functional Requirements
* The login system will provide protections to user's sensitive information.
* The Login system will also allow different Functionality for all kind of users.
* Documentation & User manual.
* Access admin account through the madein-JLM web site.

### Risk Management

| * | Risk  | risk to project | chance of risk actually accouring | measures taken | action in case of risk accouring |
|---| ----- | --------------- | --------------------------------- | -------------- |---------------------- |    
|1| a user bid on an non existing item  |  2   |    1     |   user massage system      |     users will communicate via massages to insure that the current item is valid                  |
|2| invalid user details | 1  | 1  | strict user authentication  | user will be forced to create a valid user account  | 
|3| user sells fictitious items | 3 | 1  | users can send complaints go admin | admin can block or remove the user |
<hr\>
### user manual


### Initial Test Plan
* Access through different accounts.
* Add/remove/edit all types of objects.
* Show all Students.
* Sort Students.
* filter Students.
* customize rating System.
