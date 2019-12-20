# Table of Contents

## [1. INTRODUCTION](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#1-introduction)

### [1.1 Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document(SDD)#11-purpose-1)

### [1.2 Scope](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document(SDD)#12-scope-1)
### [1.3 Overview of Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document(SDD)#13-overview-of-document-1)
### [1.4 Motivation](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document(SDD)#14-motivation-1)
### [1.5 Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#15-design-approach-1)
### [1.5.1 Scrum Board with Tasks](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#151-scrum-board-with-tasks-1)


## [2. ARCHITECTURE DESIGN](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#2-architecture-design-1)
### [2.1 Architecture Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#21-architecture-design-1)
### [2.1.1 Profile Management](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#211-profile-management-1)
### [2.1.2 Options Menu](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#212-options-menu-1)
### [2.2 Class Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#22-class-diagram-1)
### [2.3 Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#23-activity-diagram-1)
### [2.4 Database Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#24-database-diagram-1)

## [3. USE CASE REALIZATIONS](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#3-use-case-realizations-1)
### [3.1 Brief Description of Figure](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#31-brief-description-of-figure-1)
### [3.1.1 GUI Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#311-gui-design-1)
### [3.1.2 Environment Design](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#312-environment-design-1)

## [4. ENVIRONMENT](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#4-environment-1) 
### [4.1 Modelling Environment](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#41-modelling-environment-1)

## [5. REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document%28SDD%29/_edit#5-references-1)



# Software Design Document (SDD) 

## 1. INTRODUCTION

### 1.1 Purpose

The purpose of this Software Design Document, "a program capable of Contents Benchmarking Benchmarking Patent" is entitled to provide the details of the project. Target audience, people who want to own and have all invention. The system will create opportunities to compare Patent contents. The program will serve to show us the similarity rate is another patent of the patent.The aim of the Patent Comparison System project is to design the “Content Comparative Patent System için to find the similarities of the contents, both innovative and different from other comparison programs, taking into account the currently used Patent comparison programs.The system will operate in two main modes. The first is “User” mode and the other is “Guest” mode. In User mode, the user will be able to compare the patent he / she wants to compare in detail and see the similarity ratio. It can also generate a patent report or search for patents. In Guest mode, the user will be able to perform limited operations on the system without being a member. In order to provide a better comprehension, this SDD includes various diagrams such as UML diagram of the project, activity diagram and block diagram.

### 1.2 Scope 
This document provides a complete description of the design of the Patent Comparison System Project. Procedures for creating, programming, and designing the system environment through Java or Python programming languages ​​will be performed. It is an object-oriented language in two languages. Java's use ranges from embedded devices to mobile phones, from corporate servers to supercomputers. We decided to use Clustering Algorithms for the operation of the system (K-Means, Neural Networks ex.) We will design our system in English. When the patents are published in Turkish patent institute, our system cannot read it because it is in pdf format. That's why we will convert those documents and save them in our database. In finding similarity, we will set limits for ourselves and act within that framework. First of all, after the completion of these parts, we intend to do the patent valuation, which is the main purpose of our project.

### 1.3 Overview of Document

The remaining chapters and their contents are listed below. 

Section 2 is the Architectural Design which describes the project development phase. Also it contains class diagram of the system and architecture design of the simulation which describes actors, exceptions, basic sequences, priorities, preconditions and postconditions. Additionally, this section includes activity diagram of scenario generator. 

Section 3 is Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained.

Section 4 is related to Environment. In this section, we have shown the sample frames of environment from the prototype and have described scenario.

### 1.4 Motivation

As 4th grade computer engineering students, we have done many researches for our graduation project. One of the main reasons we chose the project was that it was a project that people could use easily and make their lives easier. As we think that we can use web based programming and search algorithms effectively, we decided to develop our project in these aspects. Our most important source of motivation is effective in our project.

### 1.5 Design Approach

In this project, we chose SCRUM to carry out our projects. SCRUM is a step-by-step software development model that enables you to build a plan successfully. Agility is just one of the features that we emphasize in this methodology. When we consider the enormous dimensions of modern software projects, scrum methodology is a method that is in the foreground in most projects in order to facilitate this complex structure and reduce the future difficulties of planning the project at the beginning. Scrum methodology approaches this problem with three principles and tries to reduce the general problems that may occur in the project.
* Agile Development
* Scrum Methodology
* Agile Process in the Project

Transparency: Ensures that processes and improvements made during project operation can be recorded instantly and presented to other developers and customers to be followed by all project managers.

Inspection: The desired products and functions in the project are delivered within a specified time period (usually in large projects, this process runs for 2 weeks) and can be evaluated before the end of the project. This is an important opportunity to prevent any mistakes at the beginning.

Adaptation: In projects, requests can vary continuously. If the requirements are evaluated at the beginning of the project and the works are carried out in this way, the requests that may occur afterwards will affect both the producer and the customer in terms of time and budget. In Scrum technology, re-evaluation is made after each delivery and the process continues according to the adapted requests. Thus, improvements can be made more easily through the raw project.
The ultimate goal in Scrum technology is to produce the desired product in the shortest possible time and with the highest quality. Keeping these difficult factors together is another important factor that increases the likelihood of being the most appropriate application development method for teamwork. Scrum process model is formed on three different roles. These; The product is divided into the owner, software development team and Scrum master. The software development team is also divided into three different roles. These are; a developer, tester and designer. In the category of external roles or side roles, there are customers, businesses, users and marketing.

Owner: User requests and status suggestions are shared with the software development team in detail. Sends requests to the team within 2 weeks. We call these weeks Sprint.
Software Development Team: Shares requirements details, requested and obtained data, through which timetable the project will be performed, result data with the product owner.

Scrum Manager: The person who acts as a bridge between Software Development Team and Product Owner. It is concerned with keeping the product at a certain standard level, dealing with negative situations that may occur during the scrum process, and removing obstacles to the team. Works with the Software Development Team but is not subject to the team.
During the meetings, the desired product is developed within the framework of the project. Figure 1 represents four sprints of the project. The product functions specified during the planning period are delivered to Sprint. The Software Development Team's work is shaped according to the Task Board and progresses according to the user requests specified by the Product Owner.[1]

![image](https://user-images.githubusercontent.com/48414530/70804406-76613180-1dc7-11ea-8c80-514a7ceb6740.png)
Figure 1

### 1.5.1 Scrum Board with Tasks

This section summarizes our overall responsibilities in this project. It consists of three parts. These; to-do list is a list that briefly summarizes what has been done and what has been done.

## TO DO
* Contact the company to get the data
* A survey will be prepared to be given to employees at TPE
* SDD's tasks will be completed
* Presentation report will be prepared
* Prepare word trees
* Design draft of website will be created.
* Logo design will be made for our project.
* Data will be processed into the database.
* Text will be prepared for the presentation.

## IN PROGRESS
* Completing the SDD.
* Preparing survey.
* Website is being designed.
* Trying on logo.
     
## DONE
* Literature Review
* SRS
* Project Web Page 
* Research and Collection of Information for Software Requirements Specification
* Project Work Plan (Will be prepared as Github wiki page)
* Meeting with the Company and Detailing the Project
* Opening a Github account and Creating a Project Group

## 2. ARCHITECTURE DESIGN

### 2.1 Architecture Design 

### 2.1.1 Profile Management

Summary: This system is used by the user and administrator. The user can enter, save and update personal information and exit the system, compare patents, view reports and search for patents. In addition, an administrator can delete an account, approve participant accounts, and add a new administrator.

Prerequisite: The user must turn on the system.

Basic array:
 * If an account is not available, the user must register.
 * The user must login to the system by entering the username and password.
 * The user can update their personal information by selecting the update button from the user menu.
 * User can search through patent search button.
 * User can compare patent using patent comparison button
 * The user can view their reports.
 * The user can browse the site without being a member.
 * The administrator can delete a user account by selecting the delete button from the admin menu.
 * The administrator can confirm a recently registered user account by selecting confirm from the admin menu.
 * The administrator can add a new administrator by selecting the Add new administrator button from the admin menu.
 * The user can exit the system by selecting the exit button.

Exception: Database connection may fail.

Message Conditions: None

### 2.1.2 Options Menu

Summary: The user can perform transactions on the system with or without a member. The user can see the similarity percentage of his searches with other patents.(Kullanıcı sistem üzerinde üye olarak ya da üye olmadan da işlem yapabilir. Kullanıcı yaptığı aramaların diğer patentlerle benzerlik yüzdelerini görebilir.)

Actor : User

Prerequisite: The user must be able to select the search from the options button.

Basic Sequence: 

* The user can search and become a member.
* The user can select the continue button without being a member.
* The user can view the search results.

Exception: None 


## 2.2 Class Diagram 
Datalarımız gelince ekleme yapacağız.


## 2.3 Activity Diagram 

![image](https://user-images.githubusercontent.com/48414530/70805352-c3de9e00-1dc9-11ea-9ac7-ac7441e215ec.png)

Figure 2 - Activity diagram

This diagram shows how our program can be used by users. The user can continue with or without a member. The user enters the search for the patent name he wishes to investigate. System searches according to similarity ratio. Then these rates are listed.

## 2.4 Database Diagram


## 3. USE CASE REALIZATIONS
### 3.1 Brief Description of Figure 

The components of the Patent Comparison System are shown in Figure X. All designed parts of the system are shown in the block diagram in the figure. The system has five main components with its own subsystems.

### 3.1.1 GUI Design 

GUI design is responsible for interaction between the actors and the system. There are four sub-systems in this design which are Main Menu, Options, Search Bar, Result Panel. 
Main Menu is a start page, participant can register, login, display the information about how to use the system, and logout from the system. The Options section is the page that the user can select according to their needs.The search bar is the page where the entered patent name is searched and similar names are listed. The result panel is the page where all similarity rates are shown.

### 3.1.2 Environment Design 

Environment Design is responsible for managing environment which the user interacts with objects.

## 4. ENVIRONMENT 

### 4.1 Modelling Environment

![image](https://user-images.githubusercontent.com/48414530/70804528-c93ae900-1dc7-11ea-9009-bf6c7402588a.png)

Figure 3 Home page

We have chosen to include titles on the homepage that may be useful to inform the user about the patent.The button at the bottom of the page directs the user to the page for patent comparison

![image](https://user-images.githubusercontent.com/48414530/70804708-30589d80-1dc8-11ea-8749-b102683ba8f5.png)

Figure 4 Menu Design

We wanted to show Search Patent, Create Report Patent and Register / Login pages as the main features of our program in the menu bar. We also chose to include a page that describes the patent process and links that may be useful.

![image](https://user-images.githubusercontent.com/48414530/70804762-55e5a700-1dc8-11ea-8f47-1555ec4fdb3f.png)

Figure 5 Login/Register

The user has 2 options to use the application. You can become a member or continue as a guest. Members have more privileges than guest users.

![image](https://user-images.githubusercontent.com/48414530/70804826-82012800-1dc8-11ea-88de-8a3db1c8b428.png)

Figure 6  Create Report Patent Page Design

In this section, we will see the similarity rates of the patents we have compared. At the same time, the system will report to the user about similarities.

![image](https://user-images.githubusercontent.com/48414530/70804886-a65d0480-1dc8-11ea-9887-e5d46e62a88c.png)

Figure 7 Search Patent Page Design

If the user wants to search for a patent, the system starts searching by obtaining the patent number and a few required information from the user. And the patents that match this information are listed.

# 5. REFERENCES
[1] Agile Hakkındaki Temel Bilgiler (2019). [Online] Available at: https://www.dijitalguru.com/scrummethodolojisi/




