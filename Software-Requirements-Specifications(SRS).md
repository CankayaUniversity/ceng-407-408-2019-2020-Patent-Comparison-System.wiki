## 1. INTRODUCTION 

1.1 Purpose

1.2 Scope of Project

1.3 Glossary

1.4 References

1.5 Overview of the Document

## 2. OVERALL DESCRIPTION

### 2.1 Product Perspective

2.1.1. Development Methodology

### 2.2 Patent Characteristic

2.2.1. Registration

## 3.  REQUIREMENTS SPECIFICATION

### 3.1 External Interface Requirements

3.1.1. User interfaces

3.1.2. Hardware interfaces

3.1.3. Software interfaces

3.1.4. Communications interfaces

### 3.2 Functional Requirements

3.2.1. Profile Management Use Case

3.2.2. Options Menu Use Case for Setting

3.2.3. Comparison Mode Use Case

### 3.3 Nonfunctional Requirement 

3.3.1 Performance Requirement

### 3.4 Software System attributes

3.4.1. Portability

3.4.2. Performance

3.4.3. Usability

3.4.4. Adaptability

3.4.5. Scalability

## 4. REFERENCES

# Software Requirements Specification

## Purpose 

The purpose of this document is to provide information and details about the project to be conducted on patent comparison. Patent comparison will be developed in our project to find similarities of different products with multiple features and to prevent the repeated use of the same names.The most important goal here is that companies will be able to follow up on their own without having to pay extra fees for patent follow-up.

## Scope of Project

Most people do not have enough information about the patent process. In addition, even if you know the process patent may not know whether he will accept of what's patents. Patent benchmarking programs, which are currently available, do not conduct content analysis. Our aim is to classify patents according to their titles and contents. According to the results, we will find the similarity rates of patents of the same class. In our project, we aim to programming with Java or Python. Our first job after our data set provided by our company will handle this data to the database. In doing so, we will explore many classification and clustering algorithms. Thanks to the structure we have established, we aim to carry out our transactions quickly and accurately.

## Glossary

A patent for an inventions is granted by government to the inventor, giving the inventor the right to stop others, for a Limited period, from making, using or selling the invention without their permission.

## References

Comparison of algorithms for patent documents clusterization
D. Kukolj ; Z. Tekic ; Lj. Nikolic ; Z. Panjkov ; M. Pokric ; M. Drazic ; M. Vitas ; D. Nemet
2012 Proceedings of the 35th International Convention MIPRO
Year: 2012 | Conference Paper | Publisher: IEEE

D. Kukolj ; Z. Tekic ; Lj. Nikolic ; Z. Panjkov ; M. Pokric ; M. Drazic ; M. Vitas ; D. Nemet "Comparison of Algorithms for Patent Documents Clusterization ", 2012 Proceedings of the 35th International Convention MIPRO,2012.

## Overview of the Document

The second part of the document describes functionalities of the Patent Comparision System.Since we use a large data set in this project, we decided to choose a NoSQL database. NoSQL databases use a variety of data models to access and manage data, including documents, charts, key-values, in-memory, and search. Such databases are, specially optimized for applications requiring large data volumes, low latency, and flexible data models. We decided that we need an e dedicated server to store the our data set. Java and python will be used as software languages. We are continuing our research on software language.

# OVERALL DESCRIPTION

## Product Perspective

### Development Methodology

## Patent Characteristic

### Registration

# REQUIREMENTS SPECIFICATION

## External Interface Requirements

### User interfaces

### Hardware interfaces

### Software interfaces

We will develop a web-based software interface during the testing phase of this project.

### Communications interfaces

There are no external communications interface requirements.

## Functional Requirements

### Profile Management Use Case

### Options Menu Use Case for Setting

Use Case:

* Patent Name
* Sector of Patent
* Patent Class
* Registered
* Reference Phase
* Unpiblished
* Search

Diagram: 

![image](https://user-images.githubusercontent.com/48414530/69176296-8c583b00-0b16-11ea-9443-c75d70a1e77b.png)

### Comparison Mode Use Case

Use Case:

* Login The System
* Enter Patent Name
* Select Patent Class
* Search Database
* Search Result 

Diagram:

![image](https://user-images.githubusercontent.com/48414530/69009071-f7f9a700-0962-11ea-897e-0109e7d08072.png)


## Nonfunctional Requirement 

### Performance Requirement

The large size of our data set will significantly delay the user finding patent similarity rate. So we're going to need a quick search algorithm in this project. In order to give the user similarity rate in a short time, we need a quick search algorithm in this Project.

## Software System Attributes

### Portability

### Performance

* Patent name search should be fast.
* The user should not be able to obtain patent names previously obtained.
* The data should be classified well in the database.

### Usability

If the participant does not fill the places that need to be filled, he / she will receive an error message.

### Adaptability

### Scalability

Many participant uses the system at a time, there is scalability requirement.

# REFERENCES

















