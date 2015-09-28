# LearnDroid

## Overview 

Moodle (Modular object-oriented dynamic learning environment) is a free and open-source learning management system which is used to create private websites with online courses for educators and trainers to achieve learning goals. It is widely used for blended learning, distance education, flipped classroom and other e-learning projects in many schools, universities, workplaces and other sectors. 

Being a software that is widely used, Moodle has been discovered to consist some issues and inconveniences of use. The purpose of this project is to provide a solution for some of these usability issues faced by students by developing an enhanced front end.

## Stakeholder Identification

* Students
* Teachers
* LMS Administration
* Institute Administrations
* System developers
* Programmers (who are going to use or refer to this open-source project)

## Constraints

This project does not concern the functionalities user engage in after viewing the notifications.
After searching for a particular user on the system, if user is found, whether a message is sent or not is not concerned.  
In the grade report, only existing data is presented. No processing of data or calculations is done.

## Product Requirements

### Functional Requirements

![](https://github.com/malinPera/CO328-project/blob/master/images/usecasediagram.png)

#### List of use cases

* View Notice Board
* View Courses
* Search user
* View grades

#### Use Case Descriptions

**Actor: Student**

**1) Use case:** View Notice Board

**Precondition:** Student is already logged in.

**Success scenario:**  
1. Student will view the notice board.  
2. The system will fetch new events (Notices, added documents, deadlines) corresponding to the student from the Moodle database.  
3. The system will present new events from all the courses the student has registered to.  

**Alternative scenario:**  
No new events since last login.  
1. System will notify the user.  
2. The use case ends.

**2) Use case:** View courses  

**Precondition:** Student is already logged in.

**Success scenario:**  
1. Student will view the course list.  
2. Student will select a course.  
3. The system will fetch course content from the Moodle database.  
4. System will display course content to the user.

**3) Use case:** Search user

**Precondition:** Student is already logged in.
 
**Success scenario:**  
1. Student will enter a name of a person.  
2. System will present the account information of the entered person.

**Alternative scenario:**   
User enters a non-existing account name.  
1. System will notify the user that the person does not exist.  
2. Use case ends.

**4) Use case:** View grades.  

**Precondition:** Student is already logged in.  

**Success scenario:**  
1. Student will indicate that he/she wants to view his/her grades.  
2. System will fetch the grades of the student from the Moodle database.
3. System will present the grade report of the student.  

**Alternative scenario:**
Unable to connect with the server.  
1.System will notify the user that the grades are not accessible.

### Non-functional Requirements  

1. Reliability Requirements  
The system must be available for service when requested by end-users. The failure rate – number of times the system fails to provide the services required by end-users – should be minimal. 
 
2. Dependability Requirements
The system should deliver a service that can justifiably be trusted by users. The end-users rely on the system to notify about new content in a correct and an efficient way.

3. Response Requirements  
The system should react to user input as quickly as possible. The user should be presented with the view of the notice board as soon as he/she logs in. Other functionalities should be efficient and quick as well.  

4. Usability Requirements  
A user should be able to learn to operate, provide input and interpret outputs of the system with ease. A well-formed graphical user-interface must be provided as well as informative error messages and well-structured user manuals.  

5. Supportability Requirements
Maintenance of the system should be easy. The plug-in should not be affected by regular Moodle updates. The LMS administrator should be able to add the plug-in to a web page without any difficulty.

##System Sequence Diagram

**View Notice Board**

![](https://github.com/malinPera/CO328-project/blob/master/images/SSDviewNoticeBoard.png)  

**View Courses**

![](https://github.com/malinPera/CO328-project/blob/master/images/SSDviewCourses.png)

**View Grades**

![](https://github.com/malinPera/CO328-project/blob/master/images/SSDViewGrades.png)

**Search User**

![](https://github.com/malinPera/CO328-project/blob/master/images/SSDSearchUser.png)

##List of domain objects identified from each use case.

#####View Notice Board

* User  
* Course  
* Forum-Post  
* Submission  
* Event  
* Quiz  
* URL
* File  
 
#####View Courses  

* User
* Course

#####View Grades  

* User
* Submission
* Quiz  
* Course
* Grade  

#####Search User  

* User  
* Role  

##Domain Model

![](https://github.com/malinPera/CO328-project/blob/878c27bc6006b3922dd4f08e700d116181238810/images/ClassDiagram_v3.png)

###Business Constraints  

Since the implementation was done using data queried from the Moodle database, there is a direct interaction between the system and the Moodle database. But, content of the Moodle database is not modified through this system. This can be identified as a business constraint of the system.  

###Aggregates  

As mentioned above, the functionality of this system is to query data from the Moodle database and present them to the user. Moodle functionalities are out of the scope of this system. Therefore, there are no data modifications carried out by users of the system or by objects within the system. Because of that, there was no need to implement any aggregates for this system.   

##Implementation  

###Service objects at the infrastructure layer  

The only external resource used in this implementation is the Moodle database. Also the only operation we are interested is querying data from it. (i.e. all CRUD operations do not have to be considered).  

Therefore several service objects were made to query the data.  

*droid_assign: This object consists of a method that retrieves the data related to assignments from the moodle data base. This is called in submission class when creating a submission object.  
*droid_courses: This consists of a method that retrieves the data of courses from the moodle data base. This is called in course class when creating a course object.	    
*droid_forums and added_file: These consist of methods that retrieves the data related to forum updates and file updates from the moodle data base. This is called in events class when creating an event object.  
*droid_quiz: This object consists of a method that retrieves the data related to quizzes from the moodle data base. This is called in quiz class when creating a quiz object.  

###User experience considerations  

The main goal of our project is to build a much more user friendly home page for Moodle. As a result we have added many features that facilitate these requirements.  

The accordion view is used in the notice board so that all the content will not be displayed, taking a lot of space in the window. Instead it will guarantee a summarized view of home page and the user can expand the section they wish to view. The content in any group is categorized course wise. To relieve the user from the burden of expanding every section a feature has been added that changes the colour of the title bar of a section when an update has occurred under that section. (eg: if a forum update has occurred the colour of the title bar of ‘new forums’ turns to red). Also content that is too old are not shown so that the user will not find the contents crowded.  

Real time suggestions are introduced in ‘Search user’ so that the user will not have to type and wait. Instead he/she can see whether the expected user is present in the list while typing. Also the suggestions include results that closely resemble with the user’s input, so that the user does not have to worry about spelling the name correctly.   

Grades are not always viewed by the user and therefore it does not need to be shown every time the user logs in. also when the user does width to see his/her grades it will be nice to have them all in one please. Hence a pop up-style dialog window is used to display the user’s grades. In addition grades for all assignments and quizzes are shown in one place so that the user will not have to go to each course page looking for them.


 