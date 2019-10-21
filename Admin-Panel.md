Software Requirements Specification




<TIME TRACKER>


Version 1.0
Created on - 21/10/2019




Table of Contents
Table of Contents	ii
1.	Introduction
1.1		Purpose
1.2  	        Document Conventions
1.3		Intended Audience and Reading Suggestions
1.4	Product Scope
1.5		References
2.	Overall Description
2.1		Product Perspective
2.2	Product Functions
2.3	User Classes and Characteristics
2.4	Operating Environment
2.5	Design and Implementation Constraints
2.6	User Documentation	
2.7	Assumptions and Dependencies
3.	External Interface Requirements
3.1		User Interfaces
3.2	Hardware Interfaces	
3.3	Software Interfaces
3.4	Communications Interfaces
4.	System Features
4.1	System Feature 1
4.2	System Feature 2 (and so on)
5.	Other Nonfunctional Requirements
5.1		Performance Requirements	
5.2	Safety Requirements
5.3	Security Requirements
5.4	Software Quality Attributes	
5.5	Business Rules
6.	Other Requirements
Appendix A: Glossary
Appendix B: Analysis Models
Appendix C: To Be Determined List









User has whole control of the project. 
There are three option that an user can do.
1. User can add a new employee
2. User can add a new project
3. User can assign new task for particular employee

# Add an Employee
User only can can add new employees.
"+user" link is given to switch to the page were user can add new employee.
 
## Requirements:
1. Name of the employee
2. Email of the employee
3. Password
4. Phone number

Once the details were entered, on clicking to "Add user" button new employee can be added.
User can view total number of users who are working currently, at user panel.

# Add a new project
Only user has the access to add new project.
"+projects" link is given to switch to the page were user can add new project.

## Requirements:
1. Name of new project

Once the name pf project is entered, on clicking to "Add Project" button, new project can be added.
User can view total number of projects that are running currently, at project panel.

# Assign a Task
User can assign new task to a particular user.
"+task" link is given to switch to the page were user can assign task.

## Requirements:
1. Name of employee
2. Description(optional)
3. Project name

Once all the details were entered, on clicking to "Assign Task" new task can be assigned.
User can view total number of tasks that are running currently, at task panel.

The Project chart in the admin view shows the complete status of the projects at different time intervals. 
The Activities table in the admin view shows the complete information about all the projects with status and editing options. Admin can modify or delete the entry by clicking on the icons.
 
If there is any notifications for user, that will be displayed on the notification block. User can read the notifications on clicking on "See all notifications" link.

# User Profile
On clicking to a profile picture, there are two links available. 
1. Profile
2. Logout

## Profile:
User can change password picture in the profile page. On clicking to the profile picture user will be prompted into a form where profile picture can be selected. Once the the "upload" button is clicked, profile picture will be uploaded.

User can change the password in profile page. In order to change password there are three fields that is, old password, new password and confirm password.

## Logout
User can logout by clicking logout button.
