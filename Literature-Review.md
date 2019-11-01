* [Abstract](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Literature-Review/_edit#abstract) 
* Introduction
* How to Get a Patent ?
 * Process
 * Fees
* Patent Searching
 * Espacenet
 * CIPO 
 * Google Patents
 * Free Patents Online
* Mapping Patent Classifications
 * Methods
 * Data
 * Distance Measures
 * Clustering
 * Portfolios

# Abstract

This thesis will increase the quality of patent search strategies in terms of time and scope in the researches carried out in Turkish Patent Institute and also mention about the benefits and requirements of patent comparison system according to the content and class that is rare in the market. In this essay, we investigate the extensive Patent Comparison literature to evaluate how this field is technologically examined. We present an analysis of the areas covered by the work and then identify five sample articles. It concludes with a full bibliography containing brief summaries of each article.

# Introduction

The invention is defined as the solution of a technical problem in industry. The most convenient way for an individual to benefit from the invention is to provide patent protection for the invention. The transformation of an invention into a patent, in other words, the registration of a patent as a result of the process, begins with the application of the inventor to a patent office. invention patent applications have often engage in Turkey in the Turkish Patent Institute. 
The steps of turning an invention into a patent are shown in figure1.

  # FOTOGRAF EKLENECEK

TPE has 45 patent classes. The purpose of our project is to find out which patent belongs to which class and then examine if there is another patent in that class with the same content. To do this, the process we first do in data warehouse is to reveal the relationships in the internal structure of the data, to find the clusters and the structures of the clusters, to make various predictions based on the existing data, to solve the internal structure of the data in short. Clustering is just one example. In this way, we will have the chance to distinguish the most similar patents of the same class and will be an important detail for us since the new patent is constantly published. In consideration of these criteria and in the light of the articles we have summarized below, we will make our project.

# How to Get a Patent ?

In order to answer the question of how to obtain a patent, it is necessary to understand the steps that make up the process. The basis of the patenting process consists of paying fees to the official institutions, writing technical specifications and filling the application forms and forwarding them to the relevant official institutions and responding to the letters and examination reports coming from the official institutions.

# Processes

*	MAKE AN APPLICATION
*	RESEARCH REQUEST
*	MAKING THE FIRST REVIEW REQUEST
*	MAKING THE SECOND REVIEW REQUEST
*	MAKING THE THIRD REVIEW REQUEST

# Fees

*	Application fee: 45 TL
*	Research fee: 590 TL
*	Inspection Fee: 355 TL
*	Patent Certificate Fee: 350 TL

# Patent Searching

There are many sites that make patent comparisons available to everyone abroad. Most of these sites allow patents published in different countries to search with selected phrases.

# Espacenet
Espacenet is the patent database from the European Patent Office (EPO). This source is the largest free patent database available with more than 90 million patents from more than 80 countries. You can download full text of entire patents. Espacenet also works with Google Translate to help translate information to and from multiple languages.
Branches of Espacenet include:

* LATIPAT: for Latin America, Spain, and Portugal
* Dutch patents from 1912 until the present

# CIPO 
The Canadian Intellectual Property Office (CIPO) oversees the Canadian patent database. Here you can search through 148 years of patents in English or French. You can search by using a:
*	keyword
*	patent document number
*	patent date
Branches of the CIPO include:
* Canadian Patent Register: focusing on human and veterinary drugs

# Google Patents
Google Patents lets you search more than 10 million granted patents and more than 4 million patent applications from around the world for free. This search includes the entire collection from the USPTO, EPO, and WIPO. Google translates the patents into English.
You can search by patent number or keyword. Along with Google Patents, you can also use Google to download the entire USPTO patent database. You'll need a fast internet connection and large hard drive due to the millions of stored records in this database.

# Free Patents Online
Sign up for an account at Free Patents Online and get access to:
*	U.S. patents and applications
*	European patents
*	WIPO documents
The quick search is only for U.S. patents, but the advanced search includes foreign patents. You can save and download the patents you find.
In Turkey, the situation is somewhat different. No patent search application will be held in Turkey. In the comparison system provided by TPE to users on its site, it is possible to search the published patents according to many different criteria (title of the invention, applicant, IPC class…). However, these applications are only used in Turkey and abroad both patents ranks according to the determined key word. There is no application for finding patent similarity rate that anyone can use.

# Mapping Patent Classifications
There are many patented products and inventions in the world. To facilitate access to patented products, we should group similar products.
This article describes the Cooperative Patent Classifications (CPC), classification of patents and portfolio analysis developed jointly by European and US patent offices. CPC replaces International Patent Classifications (IPC) of the World Intellectual Property Organization. This article contains information to update previously PC-based routines for CPC and rethink various parameter selections.

# Methods
There are multiple methods for patent classification. These are data, distance measures, clustering and portfolios. I will briefly explain these methods.
* Data: On January 11, 2017, patent data was collected from USPTO and Patents View3. The data set contains 5,175,268 utility patents. Each patent is classified in one or more CPC classes. in this way we can classify data sets from the past to the present.
* Distance Measures : The 5M+ patents cite 7,203,533 patents. First, in article constructed a 2-mode matrix of the 654 classes. This matrix was then used for computing the symmetrical 1-mode matrices of 654 * 654 Jaccard and cosine values, respectively. 
Equations (1) and (2) provide the formulas for calculating Jaccard and cosine similarity between two random variables.











