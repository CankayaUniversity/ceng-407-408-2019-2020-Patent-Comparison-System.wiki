
![Ekran Görüntüsü (36)](https://user-images.githubusercontent.com/48414530/81444530-f7a6cf80-917f-11ea-9e26-8675dacf383c.png)

# Table of Contents

# 1.	Introduction	
## 1.1	Company Background	
## 1.2	Problem Statement	
## 1.3	Background or Related Work	
## 1.4	Solution Statement	
## 1.5	Contribution	
# 2.	Literature Search	
## 2.1	Library Research	
## 2.2	Internet Research	
# 3.	Summary	
## 3.1	Summary of Conceptual Solution	
## 3.2	Technology Used	
# 4.	Software Requirements Specification	
## 4.1	Introduction	
### 4.1.1	Purpose	
### 4.1.2	Scope of Project	
### 4.1.3	Glossary	
### 4.1.4	References	
### 4.1.5	Overview of Document	
## 4.2	Overall Description	
### 4.2.1	Product Perspective	
### 4.2.2	Development Methodology	
### 4.2.3	Product Functions	
### 4.2.4	User Characteristics	
### 4.2.5	Constraints	
### 4.2.6	Assumptions and Dependencies	
## 4.3	Requirements Specification	
### 4.3.1	External Interface Requirements	
### 4.3.2	Functional Requirements	
### 4.3.3	Performance Requirements	
### 4.3.4	Design constraints	
### 4.3.5	Software system attributes	
### 4.3.6	Other Requirements	
# 5.	Software Design Description	
## 5.1	Introduction	
### 5.1.1	Purpose	
### 5.1.2	Scope	
### 5.1.3	Glossary	
### 5.1.4	References	
### 5.1.5	Overview of document	
## 5.2	Deployment diagram	
## 5.3	Architecture design (You can use your sections and headers)	
### 5.3.1	SDD subsections here…	
### 5.3.2	SDD subsections here…	
## 5.4	Data structure design (You can use your sections and headers)	
## 5.5	Use case realizations	
### 5.5.1	Use Case: Use Case 1 (Add use cases here)	
### 5.5.2	Use Case: Use Case 2 (Add use cases here) and so on…	
## 5.6	Interface design	
## 5.7	Help system design	
## 5.8	Index	
# 6.	Test Plan	
## 6.1	Introduction	
### 6.1.1	Version Control	
### 6.1.2	Overview	
### 6.1.3	Scope	
### 6.1.4	Terminology	
## 6.2	Features to be tested	
### 6.2.1	Login (LG) << Specify the name and acronym of the feature here	
### 6.2.2	Add User (AU) << Specify the name and acronym of the feature here	
## 6.3	Features not to be testes	
## 6.4	Item pass / fail criteria	
### 6.4.1	Exit Criteria	
## 6.5	References	
## 6.6	Test design specifications	
### 6.6.1	Login (LG) (Features to be tested)	
### 6.6.2	Add User (AU) (Features to be tested)	
# 6.7	Detailed Test Cases	
### 6.7.1	LG.AD.01	
### 6.7.2	LG.AD.02	
# 7.	Test Results	
## 7.1	Individual Test Results	
## 7.2	Summary of Test Results	
## 7.3	Exit Criteria	
## 7.4	Known Problems	
## 7.5	Conclusion	
# 8.	Conclusions	
# Acknowledgement	
# References	
# Appendices	

 
# Abstract

The abstract should contain a very short description (100 - 250 words) of the report. When you write the abstract, imagine that the reader will not read anything else, but you must get your major point across immediately. This, in fact, is what abstracts are all about. Keep in mind that an abstract represents a very short summary of the entire report and should not simply be a subset of the introduction or conclusion section. 
First state the a) problem to be solved, and then b) your solution. Then specify c) your key results from the work and what you learned from the research.

# Key words:

This section describes the least 3 key words of the project. (Please refer key word description list provided by YÖK)

# Özet:

Özet bölümü raporun çok kısa (100 – 250 kelime) olarak tanımını içermelidir. Özet yazarken, okuyucunun başka bir şey okumayacağı düşünülmelidir ama sadece önemli noktaların üzerinde durulmalıdır. Aslında bu bölüm tümü hakkındadır. Bu bölüm tüm raporun kısa bir özeti olduğu unutulmamalıdır ve giriş ve sonuç bölümlerinin bir alt elemanı değildir.
İlk bölüm a) çözülecek problem ve sonra b) senin çözümün, c) çalışma sonucunda öğrendiklerinden çıkardığın önemli sonuçlar.

# Anahtar Kelimeler:

Bu bölümde projeyi anlatan temel kelimeler kullanılacak.

 
# 1.	  Introduction

The introduction should be approximately 0.5 to one page in length, and should contain the following information: 

## 1.1	Company Background

ONUR is a leading engineering and system integration provider company based in Turkey. ONUR has been providing value-added services in both defense and civil communication fields since 1980.  
ONUR initially started to operate as a sub-contractor for larger companies, especially in their military projects electrification and electronics installation works. After a few years of experience, ONUR was awarded projects from the Turkish MOD/NATO for Turkish and US Bases around Turkey as the main contractor.
ONUR became an incorporation in 1991 to accommodate the growing work capacity. Due to our many years of experience with foreign companies in the contracting field, we are also carrying out representation activities for several reputable foreign companies in Turkey for the sales and integration of their products. Our main clients for these activities are Turkish MOD, Army, Navy, Air Force, Railways, State Airports General Directorate, Turkish Telecom, Turkish State Meteorological Service.
Onur Mühendislik has 4 main fields of activity:
*	Voice Communication Systems
*	Air Traffic Control Systems
*	Network Supported Capability and Communication Systems
*	Cyber Security Solutions
They work with civil and military customers in the areas they operate.

## 1.2	Problem Statement

When people apply for patents, it is a long process to look for similar patents and have patents approved. Here we have developed a platform to shorten time and enable people to learn patent results more easily. This platform has increased the quality of the patent search process in terms of time and scope in the research conducted at the Turkish Patent Institute. This project also continues to demonstrate limited comparison features of existing patent comparison systems and to develop an alternative, more advanced patent comparison system.

Briefly, the invention is defined in the art as the solution of a technical problem. The most convenient way for an individual to benefit from the invention is to provide patent protection for the invention. The transformation of an invention into a patent (registration as a patent) is the result of the process that begins when the inventor applies to a patent office. The inventors have in Turkey, Turkish Patent Institute is doing patent application. TPE has 45 patent classes. The purpose of our project is to find out which patent belongs to which class and whether there is another patent with the same content in the same class.

## 1.3	Related Work

Our program, which works on patent search and similarity display, has variants that perform similar operations. There are a lot of sites available for patent comparison. These search algorithms allow you to search through patents using specific phrases , keywords, patent number, etc.

*	USPTO Patent Database
USPTO has its own patent database. This resource is free to use.USPTO offers full text of U.S. patents and patent applications from 1790 until the present.
You can search by between 1790 to 1975:
*	date
*	classification number
*	patent number

You can search by from 1976 until the present:

*	patent number
*	date of issue
*	technical features in the patent
*	keyword
*	name of inventors
*	name of company
*	date of application 


*	Espacenet
The official database of the European Patent Office (EPO). This is the largest free patent database with more than 90 million patents. You can download the full-text part of patents. 

*	CIPO 
The Canadian Intellectual Property Office (CIPO) oversees the Canadian patent database. Here you can search for patents obtained since the 1870s in French or English. You can search for patents using the following:
•	keyword
•	patent document number
•	patent date
Branches of the CIPO include:
•	Canadian Patent Register: focusing on human and veterinary drugs

*	Google Patents
This search includes the entire data set in the USPTO, EPO, and WIPO. Google translates the patents into English. Like CIPO, you can search by patent number or keyword. 

*	Free Patents Online

Sign up for an account at Free Patents Online and get access to:

*	U.S. patents and applications
*	European patents
*	WIPO documents

The quick search is only for U.S. patents, but the advanced search includes foreign patents. You can save and download the patents you find.[6] These search algorithms allow you to search through patents using specific phrases. In the comparison system provided by TPE to users on its site, it is possible to search the published patents according to many different criteria (the title of the invention, applicant, IPC class…). There is no algorithm to find an existing patent similarity rate.


## 1.4	Solution Statement

As we mentioned above, TPE has 45 patent classes. Our solution in our project is to find out which patent belongs to which class and if there is another patent with the same content in the same class. In this way, we offer a faster and more effective program to our users.


## 1.5	Contribution

Our solution is designed to develop any existing system.
Background: Our database has been selected for serial and effective results in the background of the project. We chose mongoDB here because of the quick search function in the articles.


# 2.	Literature Search

While working on your project, you have compiled a database of literature that supports your work. Literature sources can and should include the following: 

## 2.1	Library Research

Start with your library. Do a keyword search of all relevant online or card catalogues. Try different keywords because massive amounts of information are indexed and you must provide the right word that happened to be used to create the original index table. 

## 2.2	Internet Research

Exploit the massive Internet resource by using the information tools. Pay attention to only credible web sites. 

# 3.	Summary

## 3.1	Summary of Conceptual Solution

This should be a conceptual description defining the solution to the problem. Avoid using code and implementation details here; instead, define the solution in terms of algorithms, pseudo code and clear mathematical reasoning. Also, use figures, tables, and statistics to get your point across. This description will be used in poster preparation.

## 3.2	Technology Used

In this project, we used Python, MongoDB and visual studio code as software tools. We preferred a NOSQL - based database for efficient search on the document.

# 4.	Software Requirements Specification

## 4.1	Introduction

### 4.1.1	Purpose

The purpose of this document is to provide information and details about the project to be conducted on patent comparison. Patent comparison will be developed in our project to find similarities of different products with multiple features and to prevent the repeated use of the same names.The most important goal here is that companies will be able to follow up on their own without having to pay extra fees for patent follow-up.

### 4.1.2	Scope of Project

Subsection of project

1.	We used MongoDB as the database management system. We preferred Django for web programming. We performed patent search with our search algorithm.
2.	Our project makes patent classification according to title and content. The patent comparison relates to the comparison of a patented product with a product intended to be produced. Patent Analysis and Comparison is indispensable for preventing negative material and moral consequences that may be encountered later and for correct R & D configuration. We realized programming with Java or Python in our project. After our data set was provided by our company, our first job was to process this data in the database. In doing so, we used various classification and clustering algorithms. Thanks to the structure we created, we performed our transactions quickly and accurately. 
3.	Our goal is for users to quickly and actively compare patents and see similarity rates. The biggest goal of the system is to perform transactions by taking less time from the users.
4.	No specification is needed.

### 4.1.3	Glossary


A patent for an inventions is granted by government to the inventor, giving the inventor the right to stop others, for a Limited period, from making, using or selling the invention without their permission.


![Ekran Görüntüsü (38)](https://user-images.githubusercontent.com/48414530/81445586-d0e99880-9181-11ea-91c9-51d3873d9c2b.png)
	
	
### 4.1.4	References

https://medium.com/@secilcor/scrum-nedi%CC%87r-6a4326951dd8(Development Meth.)

https://www.synopsys.com/blogs/software-security/top-4-software-development-methodologies/(Development Meth.)

### 4.1.5	Overview of Document

The remaining content of our SRS document includes product content and usage interfaces. 
Our SRS document is organized in two stages. The first is to determine the specifications at the beginning of the project and the second is during the project coding. 

## 4.2	Overall Description

This section of the SRS should describe the general factors that affect the product and its requirements. This section does not state specific requirements. Instead, it provides a background for those requirements, which are defined in detail in Section 3 of the SRS, and makes them easier to understand.

### 4.2.1	Product Perspective

This subsection of the SRS should put the product into perspective with other related products. If the product is independent and totally self-contained, it should be so stated here. If the SRS defines a product that is a component of a larger system, as frequently occurs, then this subsection should relate the requirements of that larger system to functionality of the software and should identify interfaces between that system and the software.  A block diagram showing the major components of the larger system, interconnections, and external interfaces can be helpful.

### 4.2.2	Development Methodology

Successful projects are managed well.Therefore, it is very important that we choose the methodology that will work best in our project.While developing the project, we have decided to use Scrum which is an agile software development methodology. Scrum; is one of the project management methodologies and it is used to manage complex software processes. In performing this management, it split the whole and follows a method based on repetition. It provides that the target is achieved through regular feedback and planning. It has a structure that is flexible for needs and open to innovations. Communication and teamwork are very important. The one most advantage of scrum is that reviewing each sprint before moving to another that testing is conducted throughout the process, so permits teams to change the scope of the project at whatever point.

### 4.2.3	Product Functions

This subsection of the SRS should provide a summary of the major functions that the software will perform. For example, an SRS for an accounting program may use this part to address customer account maintenance, customer statement, and invoice preparation without mentioning the vast amount of detail that each of those functions requires.  Sometimes the function summary that is necessary for this part can be taken directly from the section of the higher-level specification (if one exists) that allocates particular functions to the software product. 


Note that for the sake of clarity 

1.	The functions should be organized in a way that makes the list of functions understandable to the customer or to anyone else reading the document for the first time.

2.	Textual or graphical methods can be used to show the different functions and their relationships. Such a diagram is not intended to show a design of a product, but simply shows the logical relationships among variables.

Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.2.3.1	Function 1 (Add a function of your product)

Describe the function in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.2.3.2	Function 2 (Add a function of your product)
Describe the function in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.2.3.3	Function 3 (Add a function of your product)
Describe the function in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.2.3.4	Function 3 (Add a function of your product) and so on…
Describe the function in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.2.4	User Characteristics
This subsection of the SRS should describe those general characteristics of the intended users of the product including educational level, experience, and technical expertise. It should not be used to state specific requirements, but rather should provide the reasons why certain specific requirements are later specified in Section 3 of the SRS.

### 4.2.4.1	User Type 1 (Add a user type here)

Describe the user type in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.2.4.2	User Type 2 (Add a user type here) and so on…

Describe the user type in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.2.5	Constraints

This subsection of the SRS should provide a general description of any other items that will limit the developer’s options. These include

1.	Regulatory policies;

2.	Hardware limitations (e.g., signal timing requirements);

3.	Interfaces to other applications;

4.	Parallel operation;

5.	Audit functions;

6.	Control functions;

7.	Higher-order language requirements;

8.	Signal handshake protocols (e.g., XON-XOFF, ACK-NACK);

9.	Reliability requirements;

10.	Criticality of the application;

11.	Safety and security considerations

### 4.2.6	Assumptions and Dependencies

This subsection of the SRS should list each of the factors that affect the requirements stated in the SRS.  These factors are not design constraints on the software but are, rather, any changes to them that can affect the requirements in the SRS. For example, an assumption may be that a specific operating system will be available on the hardware designated for the software product. If, in fact, the operating system is not available, the SRS would then have to change accordingly.
 
## 4.3	Requirements Specification

### 4.3.1	External Interface Requirements

This should be a detailed description of all inputs into and outputs from the software system. It should complement the interface descriptions in section 2 and should not repeat information there.  It should include both content and format as follows:
1.	Name of item;

2.	Description of purpose;

3.	Source of input or destination of output;

4.	Valid range, accuracy, and/or tolerance;

5.	Units of measure;

6.	Timing;

7.	Relationships to other inputs/outputs;

8.	Screen formats/organization;

9.	Window formats/organization;

10.	Data formats;

11.	Command formats;

12.	End messages.



### 4.3.1.1	User interfaces

Our software works actively on all web-based platforms. In the user interface, you can:
o	Register to the system,
o	Login the system,
o	Search for patents,
o	Update the patent database,
o	Create a patent report,
o	Create a simple Patent report (for non-members).
Unlike the user, the administrator can do the features listed below.
o	Test and train the system,
o	You can comment on files uploaded by the user,
o	Adding data to the database,
o	Will be able to access information uploaded by the user,
o	Data statistics on uploaded files.

### 4.3.1.2	Hardware interfaces

Describe the hardware interfaces in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.3.1.3	Software interfaces

We developed a web-based software interface during the testing phase of this project. We used the following programs at the software stage.
*	Visual Studio Code
*	Django
*	MongoDB

### 4.3.1.4	Communications interfaces

There are no external communications interface requirements.

### 4.3.2	Functional Requirements

Functional requirements should define the fundamental actions that must take place in the software in accepting and processing the inputs and in processing and generating the outputs. These are generally listed as “shall” statements starting with “The system shall …”
These include
a.	Validity checks on the inputs

b.	Exact sequence of operations

c.	Responses to abnormal situations, including

1.	Overflow

2.	Communication facilities

3.	Error handling and recovery

d.	Effect of parameters

e.	Relationship of outputs to inputs, including

1.	Input/output sequences

2.	Formulas for input to output conversion

It may be appropriate to partition the functional requirements into subfunctions or subprocesses. This does not imply that the software design will also be partitioned that way.

### 4.3.2.1	Functional Requirement 1 (Add a functional requirement)

Describe the function requirement in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.3.2.2	Functional Requirement 2 (Add a functional requirement)

Describe the function requirement in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.3.2.3	Functional Requirement 3 (Add a functional requirement) and so on…

Describe the function requirement in detail. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

### 4.3.3	Performance Requirements

This subsection should specify both the static and the dynamic numerical requirements placed on the software or on human interaction with the software as a whole. Static numerical requirements may include the following:
a.	The number of terminals to be supported;
b.	The number of simultaneous users to be supported;
c.	Amount and type of information to be handled.
Static numerical requirements are sometimes identified under a separate section entitled Capacity. Dynamic numerical requirements may include, for example, the numbers of transactions and tasks and the amount of data to be processed within certain time periods for both normal and peak workload conditions.
All of these requirements should be stated in measurable terms.
For example:
“95% of the transactions shall be processed in less than 1 s.” rather than, “An operator shall not have to wait for the transaction to complete.”
NOTE:  Numerical limits applied to one specific function are normally specified as part of the processing subparagraph description of that function.
4.3.4	Design constraints
This should specify design constraints that can be imposed by other standards, hardware limitations, etc.
4.3.4.1	Standards compliance
This subsection should specify the requirements derived from existing standards or regulations. They may include the following:
a.	Report format;
b.	Data naming;
c.	Accounting procedures;
Audit tracing.
For example, this could specify the requirement for software to trace processing activity. Such traces are needed for some applications to meet minimum regulatory or financial standards. An audit trace requirement may, for example, state that all changes to a payroll database must be recorded in a trace file with before and after values.

### 4.3.5	Software system attributes

There are a number of attributes of software that can serve as requirements. It is important that required attributes be specified so that their achievement can be objectively verified. Subsections provide a partial list of examples.

### 4.3.5.1	Reliability

This should specify the factors required to establish the required reliability of the software system at time of delivery.

### 4.3.5.2	Availability

This should specify the factors required to guarantee a defined availability level for the entire system such as checkpoint, recovery, and restart.

### 4.3.5.3	Security

This should specify the factors that protect the software from accidental or malicious access, use, modification, destruction, or disclosure. Specific requirements in this area could include the need to
a.	Utilize certain cryptographical techniques;
b.	Keep specific log or history data sets;
c.	Assign certain functions to different modules;
d.	Restrict communications between some areas of the program;
e.	Check data integrity for critical variables.

### 4.3.5.4	Maintainability

This should specify attributes of software that relate to the ease of maintenance of the software itself. There may be some requirement for certain modularity, interfaces, complexity, etc. Requirements should not be placed here just because they are thought to be good design practices.

### 4.3.5.5	Portability

This should specify attributes of software that relate to the ease of porting the software to other host machines and/or operating systems. This may include the following:
a.	Percentage of components with host-dependent code;
b.	Percentage of code that is host dependent;
c.	Use of a proven portable language;
d.	Use of a particular compiler or language subset;
e.	Use of a particular operating system.

### 4.3.6	Other Requirements

Describe any other requirements. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.
 
# 5.	Software Design Description

## 5.1	Introduction

### 5.1.1	 Purpose

The purpose of this Software Design Description, "a program capable of Contents Benchmarking Benchmarking Patent" is entitled to provide the details of the project. Target audience, people who want to own and have all invention. The system will create opportunities to compare Patent contents. The program will serve to show us the similarity rate is another patent of the patent. The aim of the Patent Comparison System project is to design the “Content Comparative Patent System için to find the similarities of the contents, both innovative and different from other comparison programs, taking into account the currently used Patent comparison programs. The system will operate in two main modes. The first is “User” mode and the other is “Guest” mode. In User mode, the user will be able to compare the patent he / she wants to compare in detail and see the similarity ratio. It can also generate a patent report or search for patents. In Guest mode, the user will be able to perform limited operations on the system without being a member.

### 5.1.2	Scope

This document provides a complete description of the design of the Patent Comparison System Project. Procedures for creating, programming, and designing the system environment through Python programming languages will be performed. We decided to use Clustering Algorithms for the operation of the system (K-Means, Neural Networks etc.) We will design our system in English. When the patents are published in Turkish patent institute, our system cannot read it because it is in pdf format. In finding similarity, we will set limits for ourselves and act within that framework. First of all, after the completion of these parts, we intend to do the patent valuation, which is the main purpose of our project.

### 5.1.3	 Glossary

![Ekran Görüntüsü (70)](https://user-images.githubusercontent.com/48415547/81449007-042f2600-9188-11ea-84c0-813b0556908b.png)

Web Site	A place on the world wide web

### 5.1.4	References

References for your SDD document.

### 5.1.5	Overview of document

Give an overview of SDD document. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph. Use this style for the paragraph.

## 5.2	Deployment diagram

![deployment](https://user-images.githubusercontent.com/48415547/82895257-98f19c00-9f5c-11ea-9fcd-43e5cf160cc2.png)

## 5.3	Architecture design (You can use your sections and headers)

Summary: This system is used by guest, user and administrator. The guest user does not need to log in. The guest can save personal information, exit system, compare patent. The user can enter, save and update personal information and exit system, compare patents, view reports and search for patents. In addition, an administrator can delete an account, approve participant accounts, and add a new administrator.

Basic arrays:

•	If an account is not available, the user must register.

•	The user must login to the system by entering the username and password.

•	The user can update their personal information by selecting the update button from the user menu.

•	User can search through patent search button.

•	User can compare patent using patent comparison button.

•	The user can view their reports.

•	The user can browse the site without being a member.

•	The administrator can delete a user account by selecting the delete button from the admin menu.

•	The administrator can confirm a recently registered user account by selecting confirm from the admin menu.

•	The administrator can add a new administrator by selecting the Add new administrator button from the admin 
        menu.

•	The user can exit the system by selecting the exit button.

Exception: Database connection may fail.

Message Conditions: None

### 5.3.1	Options Menu

Summary: The user can perform transactions on the system with or without a member. The user can see the similarity percentage of his searches with other patents.(Kullanıcı sistem üzerinde üye olarak ya da üye olmadan da işlem yapabilir. Kullanıcı yaptığı aramaların diğer patentlerle benzerlik yüzdelerini görebilir.)

Actor : User

Prerequisite: The user must be able to select the search from the options button.

Basic Sequence:

The user can search and become a member.

The user can select the continue button without being a member.

The user can view the search results.

Exception: None

### 5.3.2	Class and Activity Diagram

![class](https://user-images.githubusercontent.com/48415547/82899799-3c927a80-9f64-11ea-9cee-354ccc9d1375.png)

![activity](https://user-images.githubusercontent.com/48415547/82900194-d5c19100-9f64-11ea-97ce-a245aab10266.png)

Figure 2 - Activity diagram

This diagram shows how our program can be used by users. The user can continue with or without a member. The user enters the search for the patent name he wishes to investigate. System searches according to similarity ratio. Then these rates are listed.




### 5.4	Data structure design (You can use your sections and headers)

![daatabase](https://user-images.githubusercontent.com/48415547/82893699-14058300-9f5a-11ea-8721-8c29f498e454.png)
	
## 5.5	Use case realizations


### 5.5.1	Use Case: Use Case 1 (Add use cases here)

![use case1](https://user-images.githubusercontent.com/48415547/82893218-57abbd00-9f59-11ea-95c2-fb5933722a1d.png)
 

### 5.5.2	Use Case: Use Case 2 (Add use cases here) and so on…

![use case2](https://user-images.githubusercontent.com/48415547/82893419-a2c5d000-9f59-11ea-9acd-11bc3dbdc066.png)

## 5.6	Interface design

![Ekran Görüntüsü (63)](https://user-images.githubusercontent.com/48415547/81448564-3ee48e80-9187-11ea-9178-749ab1886035.png)
Figure 1 Home Page

![Ekran Görüntüsü (65)](https://user-images.githubusercontent.com/48415547/81448607-5459b880-9187-11ea-8f09-bbcb5f55b957.png)
Figure 2 Our Vision

![Ekran Görüntüsü (67)](https://user-images.githubusercontent.com/48415547/81448612-5754a900-9187-11ea-9336-b8b3285f5b98.png)

Figure 3 Form

## 5.7	 Help system design

## 5.8 Index
 


 

# 6.	Test Plan

## 6.1	Introduction

### 6.1.1	Version Control

![Ekran Görüntüsü (40)](https://user-images.githubusercontent.com/48414530/81446236-2bcfbf80-9183-11ea-8281-775cfef8a511.png)

		
### 6.1.2	Overview

In the testing phase of our project, the effectiveness of our patent comparison system has been tested. At the end of this test, we aimed to show how reliable our project is and how useful it is.

### 6.1.3	Scope

The efficiency of our project has been determined within the scope of this document. Briefly, it covers the topics on which our project has been tested. These topics
*	General Analysis of Patents
*	Similarity Ratios
*	Ranking Speed of Similar Patents

### 6.1.4	Terminology

![Ekran Görüntüsü (42)](https://user-images.githubusercontent.com/48414530/81446971-6c7c0880-9184-11ea-9d27-a82dead4f927.png)


## 6.2	Features to be tested

We tried to test every detail in our system. Our patent insertion system, patent similarity system, we finally tested our system of presenting similar patents.

### 6.2.1	Adding a Patent (AP) 

In this section, the user enters the patent content. There are 2 types of users. Users will save the content of the invention to the system. This is the part where we check whether the patent data saved in the system by our users are recorded correctly or not.

### 6.2.2	Patent Comparison (PC) 

In this section, we tested the system that allows users to compare patent files with other patent contents in the system and test the similarity given on the screen.

### 6.2.3	  Patent Result (PR)  

In this section, we tested the patents listed for our users.

## 6.3	Features not to be testes

We will determine the criteria for the patent comparison algorithm ourselves. These criteria may vary from person to person, so we cannot test the accuracy of the similarity rate.

## 6.4	Item pass / fail criteria
*	Item Pass

In order to accept that our application is successful, the components in our system must work synchronously. All three components in our system (patent insertion, patent comparison, patent result) should work flawlessly.

*	Fail Criteria

In order for our system to be considered unsuccessful, our patent addition, patent comparison and patent result display components should not work effectively.

### 6.4.1	Exit Criteria

*	100% Test scenarios all worked effectively.
*	60% Patent addition and patent comparison components worked effectively on the system.
*	0% No components we have prepared in our system have worked.


## 6.5	References

*	https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document(SDD)
*	https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications(SRS)

## 6.6	Test design specifications

### 6.6.1	Useful_Information Button(GUI_Info)

User can access detailed information about the patent by using this button.

### 6.6.2	User Login Button (GUI_UserLog)

The user must login to the system by entering the password in order to use the system.

### 6.6.3	 Guest Login Button(GUI_GuesstLog)

Users who want to use the application as a guest can use this button

### 6.6.4	 See_Old_Reports Button(GUI_SeeRep)

Member users can use this button to see all the results of their comparison.

### 6.6.5	Make_New_Comparison Button (GUI_NewComp)

All users can use this button to compare their patents.

### 6.6.6	 Yes_Patent Button(GUI_Yespat)

User will use this button if he/she patent owner

## 6.6.7	 No_Patent Button(GUI_Nopat)

If the user is not a patent holder, he/she will use this button

### 6.6.8	Save_Info Button(GUI_Save)

The user will use this button after entering the data to be entered. The data is saved to the database.

### 6.6.9	Exit_Button(GUI_Ex)

Participant can close the application with selecting “Exit” button.

### 6.6.10	Admin Login (GUI.ADLG)

Admin have to login to the system by entering password for being able to change patent.

### 6.6.11	 Admin Control (GUI.ADC_ADDQ)

Administrators can check the patent contents by entering the system.

### 6.6.12	Admin Control Delete Patent (GUI.ADC_DELQ)

Admins can delete patent from the system by entering the patent ID of the information from the information list.

### 6.6.13	Admin Control Update Patent(GUI.ADC_UPDQ)

Admins can update patent from the system by entering the patent ID of the information from the information list.




### 6.6.14	Test Cases


![Ekran Görüntüsü (44)](https://user-images.githubusercontent.com/48414530/81446785-1e670500-9184-11ea-863e-f36ee6ee4014.png)


### 6.6.15	Adding a Patent (AP)

Our members can add patents to our system.

### 6.6.16	 Patent Comparison (PC)

Those who use it with the patent comparison system can make a patent comparison.

### 6.6.17	Patent Result (PR)

Users see the patent results they compare.


### 6.6.17.1	Test Cases

![Ekran Görüntüsü (45)](https://user-images.githubusercontent.com/48414530/81447080-a3eab500-9184-11ea-8e65-433381fc61a8.png)

## 6.7	Detailed Test Cases

### 6.7.1	AP.AD.01

![Ekran Görüntüsü (52)](https://user-images.githubusercontent.com/48414530/81447529-79e5c280-9185-11ea-839d-c6b4130fa17d.png)

### 6.7.2	AP.GT.01

![Ekran Görüntüsü (53)](https://user-images.githubusercontent.com/48414530/81447531-7a7e5900-9185-11ea-9772-37d64db338ee.png)


### 6.7.3	PC.AD.01

![Ekran Görüntüsü (54)](https://user-images.githubusercontent.com/48414530/81447533-7b16ef80-9185-11ea-9a77-9b5c88d9dd3f.png)

### 6.7.4	PC.GT.01


![Ekran Görüntüsü (55)](https://user-images.githubusercontent.com/48414530/81447535-7b16ef80-9185-11ea-8854-97d8555e0643.png)			-

### 6.7.5	PR.AD.01


![Ekran Görüntüsü (56)](https://user-images.githubusercontent.com/48414530/81447537-7b16ef80-9185-11ea-9a96-94304c3a4dd1.png)

### 6.7.6	PR.GT.01


![Ekran Görüntüsü (57)](https://user-images.githubusercontent.com/48414530/81447538-7baf8600-9185-11ea-8b06-30921081cece.png)



# 7.	Test Results
## 7.1	Individual Test Results


					
## 7.2	Summary of Test Results


## 7.3	Exit Criteria


## 7.4	Known Problems

Describe here any known problems.

## 7.5	Conclusion

In this section describe the decision whether the product is ready for use or not.
 
# 8.	Conclusions

State what you learned from your work. Sometimes this section is labeled Conclusion, Summary or Concluding Remarks. In this section: 
•	Summarize what you did. This can be viewed as the evidence. 
•	State what you learned (the actual conclusions that you a drawing). 
•	State future work and directions, and then list any open problems. 
List the advantages and disadvantages of your work. In what ways is your solution deficient or lacking? You are not divulging a weakness in your work when you state problems that still remain. You may also have a separate section for future work.
Acknowledgement
Acknowledge any individuals who have helped you during the course of the project, including your project advisor. If you have been supported by a company or a scholarship, then this should also be gratefully acknowledged. 
References
All senior projects, especially research-oriented projects, should include at least a few references to the literature. You can choose any style, but be consistent and complete in your reference list. You should pick a particular style such as one promoted by a technical society (ACM, IEEE, SPIE, API, or AIP).
Appendices
Include brief code fragments, and illustrations of results that are too verbose for the body of your report. Reference these in the body of your report. If you have a lot of raw data that you think might be interesting, you can place examples of that here as well.
