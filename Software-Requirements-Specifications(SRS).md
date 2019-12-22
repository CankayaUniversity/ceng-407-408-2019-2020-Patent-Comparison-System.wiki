## 1. INTRODUCTION 

* [1.1 Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#purpose)

* [1.2 Scope of Project](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#scope-of-project)

* [1.3 Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#glossary)

* [1.4 References](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#references)

* [1.5 Overview of the Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#overview-of-the-document)

## 2. OVERALL DESCRIPTION

* [2.1 Product Perspective](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#product-perspective)

* [2.1.1. Development Methodology](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#development-methodology)

### 2.2 Patent Characteristic

* [2.2.1. Registration](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#registration)

## 3.  REQUIREMENTS SPECIFICATION

### 3.1 External Interface Requirements

* [3.1.1. User interfaces](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#user-interfaces)

* [3.1.2. Hardware interfaces](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#hardware-interfaces)

* [3.1.3. Software interfaces](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#software-interfaces)

* [3.1.4. Communications interfaces](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#communications-interfaces)

### 3.2 Functional Requirements

* [3.2.1. Profile Management Use Case](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#profile-management-use-case)

* [3.2.2. Comparison Mode Use Case](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#comparison-mode-use-case)

### 3.3 Nonfunctional Requirement 

* [3.3.1 Performance Requirement](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#performance-requirement)

### 3.4 Software System attributes

* [3.4.1. Portability](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#portability)

* [3.4.2. Performance](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#performance)

* [3.4.3. Usability](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#usability)

* [3.4.4. Adaptability](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#adaptability)

* [3.4.5. Scalability](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications%28SRS%29/_edit#scalability)

## 4. REFERENCES

# Software Requirements Specification

## 1.1 Purpose 

The purpose of this document is to provide information and details about the project to be conducted on patent comparison. Patent comparison will be developed in our project to find similarities of different products with multiple features and to prevent the repeated use of the same names.The most important goal here is that companies will be able to follow up on their own without having to pay extra fees for patent follow-up.

## 1.2 Scope of Project

Currently the patent comparison programs is to do content analysis. Our goal is to make the patent classification based on the title and content. Patent comparison relates to comparing a patented product to a product intended to be produced. Patent Analysis and Comparison is indispensable for preventing the negative material - spiritual consequences that may be encountered later and for correct R & D structuring. In our project, we aim to program with Java or Python. Once our data set is provided by our company, our first job will be to process this data into the database. In doing so, we will explore several classification and clustering algorithms. If we want to give a few examples; k-means, Bayes Classifier ex. Thanks to the structure we have established, we aim to carry out our transactions quickly and accurately.


## 1.3 Glossary

A patent for an inventions is granted by government to the inventor, giving the inventor the right to stop others, for a Limited period, from making, using or selling the invention without their permission.

## 1.4 References

D. Kukolj ; Z. Tekic ; Lj. Nikolic ; Z. Panjkov ; M. Pokric ; M. Drazic ; M. Vitas ; D. Nemet "Comparison of Algorithms for Patent Documents Clusterization ", 2012 Proceedings of the 35th International Convention MIPRO,2012.

Loet Leydesdorff; Dieter Franz KoglerBowen Yan "Mapping patent classifications: portfolio and statistical analysis, and the comparison of strengths and weaknesses", September 2017.

Wang Chong-feng "The quality difference analysis between environmental patents and non-environmental patents in China", 2011 International Conference on Management Science & Engineering 18th Annual Conference Proceedings.

Yueli Tang ; Shengwei Hu "Comparison of micro auto patents between China an foreign company based on Patent Map", 2011 International Conference on Business Management and Electronic Information.

## 1.5 Overview of the Document

The second part of the document describes functionalities of the Patent Comparision System.Since we use a large data set in this project, we decided to choose a NoSQL database. NoSQL databases use a variety of data models to access and manage data, including documents, charts, key-values, in-memory, and search. Such databases are, specially optimized for applications requiring large data volumes, low latency, and flexible data models. We decided that we need an e dedicated server to store the our data set. Java and python will be used as software languages. We are continuing our research on software language.

# OVERALL DESCRIPTION

## 2.1 Product Perspective

### 2.1.1 Development Methodology

Successful projects are managed well.Therefore, it is very important that we choose the methodology that will work best in our project.While developing the project, we have decided to use Scrum which is an agile software development methodology. Scrum; is one of the project management methodologies and it is used to manage complex software processes. In performing this management, it split the whole and follows a method based on repetition. It provides that the target is achieved through regular feedback and planning. It has a structure that is flexible for needs and open to innovations. Communication and teamwork are very important.
The one most advantage of scrum is that reviewing each sprint before moving to another that testing is conducted throughout the process, so permits teams to change the scope of the project at whatever point.


## Patent Characteristic

### 2.2.1 Registration

We will use the database in the registration system of this project. We will create a database with the data sets. In order to search the system, we need to categorize the data in the database. This way, we will be able to easily access the data in our registration system and compare the similarity rate.

# REQUIREMENTS SPECIFICATION

## 3.1External Interface Requirements

### 3.1.1 User interfaces

Our software will be able to work actively on all web-based platforms.
What you can do in the user interface:

* Register to the system,
* Login to the system,
* Search for patents,
* Update Patent database,
* Create Patent report,
* Create Simple Patent report(for Non-members)

Unlike the user, the administrator will be able to make the features listed below.

* Test and train the system,
* Can comment on files uploaded by the user,
* Add data to database,
* Will be able to access the information uploaded by the user,
* Can data statistics in uploaded files 


### 3.1.2 Hardware interfaces

### 3.1.3 Software interfaces

We will develop a web-based software interface during the testing phase of this project.

### 3.1.4 Communications interfaces

There are no external communications interface requirements.

## 3.2 Functional Requirements

### 3.2.1 Profile Management Use Case

Use Case:
* Register
* Login
* Sign Up
* Validation
* Exit

Diagram:

![image](https://user-images.githubusercontent.com/48414530/69949809-40889700-1503-11ea-8670-0c8bc38f9589.png)

Figure 3.2.1

### 3.2.2 Comparison Mode Use Case

Use Case:

* Login 
* Enter Patent Name
* Search Patent 
* Create Patent Report 
* Create Simple Patent Report 

Diagram:

![image](https://user-images.githubusercontent.com/48414530/69949058-cdcaec00-1501-11ea-8ebf-5d876c19dad6.png)

Figure 3.2.2

##3.3 Nonfunctional Requirement 

### 3.3.1 Performance Requirement

The large size of our data set will significantly delay the user finding patent similarity rate. So we're going to need a quick search algorithm in this project. In order to give the user similarity rate in a short time, we need a quick search algorithm in this Project.

## 3.3.2 Software System Attributes

### 3.3.3 Portability

### 3.3.4 Performance

* Patent name search should be fast.
* The user should not be able to obtain patent names previously obtained.
* The data should be classified well in the database.

### 3.3.5 Usability

If the participant does not fill the places that need to be filled, he / she will receive an error message.

### 3.3.6 Adaptability

### 3.3.7 Scalability

Many participant uses the system at a time, there is scalability requirement.

# REFERENCES

https://medium.com/@secilcor/scrum-nedi%CC%87r-6a4326951dd8(Development Meth.)
https://www.synopsys.com/blogs/software-security/top-4-software-development-methodologies/(Development Meth.)

















