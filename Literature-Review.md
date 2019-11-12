* [Abstract](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Literature-Review/_edit#abstract) 
* [Introduction](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Literature-Review/_edit#introduction)
* [How to Get a Patent ?](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Literature-Review/_edit#how-to-get-a-patent-)
  *  What should be done before Application?
  *  Process
  *  Fees
* [Patent Searching](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Literature-Review/_edit#patent-searching)
  *  USPTO Patent Database
  *  Espacenet
  *  CIPO
  *  Google Patents
  *  Free Patents Online
* [Mapping Patent Classifications](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Literature-Review/_edit#mapping-patent-classifications)
 * [Methods](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Literature-Review/_edit#methods)
   *  Data
   *  Distance Measures
   *  Clustering
   *  Portfolios
* [REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Literature-Review/_edit#references)

#                      REVIEW OF PATENT PUBLISHING PROCESSES AND PATENT COMPARISON

## Abstract

This thesis will increase the quality of patent search strategies in terms of time and scope in the researches carried out in Turkish Patent Institute.It will also discuss the benefits and requirements of the patent benchmarking system according to the scarce content and class on the market.In this essay, we investigate the extensive Patent Comparison literature to evaluate how this field is technologically examined. We present an analysis of the areas covered by the work and then identified five sample articles. It concludes with a full bibliography containing brief summaries of each article.

## Introduction

The invention is defined as the solution of a technical problem in industry. The most convenient way for an individual to benefit from the invention is to provide patent protection for the invention. The transformation of an invention into a patent, in other words, the registration of a patent as a result of the process, begins with the application of the inventor to a patent office. invention patent applications have often engaged in Turkey in the Turkish Patent Institute. The steps of turning an invention into a patent are shown in figure 1.

 ![image](https://user-images.githubusercontent.com/48414530/68037873-c4b7e680-fcd9-11e9-8054-6282d455a818.png)

TPE has 45 patent classes. The purpose of our project is to find out which patent belongs to which class and then examine if there is another patent in that class with the same content. First of all, the process we do in the data warehouse is to reveal the relationships in the internal structure of the data, to find the clusters and the structures of the clusters and to make various predictions based on the existing data. In short, the internal structure of data is to solve.Clustering is just one example. In this way, we will have the chance to distinguish the most similar patents of the same class and it will be an important detail for us since the new patent is constantly published. In considering this criteria and in the light of the articles we have summarized below, we will make our project.[4]


## How to Get a Patent ?

In order to answer the question of how to obtain a patent, it is necessary to understand the steps that constitute the process.The formal institutions of the process of obtaining a patent to pay fees and fill in application forms and writing technical specifications and official official institutions institutions and review relevant articles from convey to it is to respond to the report.We can examine the process of obtaining patents in 3 main titles.These are financial, technical and bureaucratic.

### What should be done before Application?

First, an expert patent attorney does preliminary research on the product, which is claimed to be an invention. If the preliminary research assistant decides it is an invention, he or she receives detailed documentation and pictures of the product. The patent attorney duly writes the patent description and sends it to the inventor for examination.The inventor makes suggestions on this description	 or makes necessary corrections/additions	/subtractions/modifications and sends them to the patent attorney.After the patent description is completed with the inventor.	

### Processes

*	MAKE AN APPLICATION
*	RESEARCH REQUEST
*	MAKING THE FIRST REVIEW REQUEST
*	MAKING THE SECOND REVIEW REQUEST
*	MAKING THE THIRD REVIEW REQUEST

### Fees(as of November 2019)


*	Application fee: 45 TL
*	Research fee: 590 TL
*	Inspection Fee: 355 TL
*	Patent Certificate Fee: 350 TL

## Patent Searching

Many sites make patent comparisons available to everyone abroad. Most of these sites allow patents published in different countries to search with selected phrases. 

### USPTO Patent Database

USPTO has its own patent database. This resource is free to use.USPTO offers full text of U.S. patents and patent applications from 1790 until the present.

You can search by between 1790 to 1975:

*    date
*    classification number
*    patent number

You can search by from 1976 until the present:

*   patent number
*   date of issue
*   technical features in the patent
*   keyword
*   name of inventors
*   name of company
*   date of application [6]


### Espacenet

The official database of the European Patent Office (EPO). This is the largest free patent database with more than 90 million patents. You can download the full-text part of patents. [6]

### CIPO 

The Canadian Intellectual Property Office (CIPO) oversees the Canadian patent database. Here you can search for patents obtained since the 1870s in French or English. You can search for patents using the following:

*	keyword
*	patent document number
*	patent date

Branches of the CIPO include:

* Canadian Patent Register: focusing on human and veterinary drugs

### Google Patents

This search includes the entire data set in the USPTO, EPO, and WIPO. Google translates the patents into English. Like CIPO, you can search by patent number or keyword. [6]

### Free Patents Online

Sign up for an account at Free Patents Online and get access to:

*	U.S. patents and applications
*	European patents
*	WIPO documents

The quick search is only for U.S. patents, but the advanced search includes foreign patents. You can save and download the patents you find.[6]
In Turkey, the situation is somewhat different. No patent search application will be held in Turkey. In the comparison system provided by TPE to users on its site, it is possible to search the published patents according to many different criteria (the title of the invention, applicant, IPC class…). However, these applications are only used in Turkey and abroad both patents rank according to the determined keyword. There is no application for finding a patent similarity rate that anyone can use.

## Mapping Patent Classifications

There are many patented products and inventions in the world. To facilitate access to patented products, we should group similar products.There are many forms of construction for patent comparison. To facilitate this benchmarking and comparison process, we can classify patents in-house. In this article, patent classification and portfolio analysis are explained. This article also revises the parameter selection of patents.[5]

## Methods

There are many methods for patent classification. These are data, distance measurements, clustering and portfolios. We will briefly explain these methods.[5]

### Data

Each of the patents contains different or similar data sets. Therefore, we can include more than one class when classifying a patent. In this way, we can easily access data sets and patent tracking.

### Distance Measures

In this article, two different equations were created to find similarity measures from 654 different data set classes. One was used to calculate the similarity of the jaccard and one of the cosine. These formulas:

![image](https://user-images.githubusercontent.com/48414530/68027816-66ccd400-fcc4-11e9-89fd-198e4b057597.png)

The jaccard matrix allows the specified patents to be counted in binary, and numerical values ​​are used to calculate cosine values. The cosine is a measure of proximity in the vector space and thus provides the measure of distance.[5]

### Clustering

Both the Jaccard and the cosine matrices were decomposed using the routine decomp.exe. classification is made through top-down hierarchical clustering. Jaccard and cosine values generated based on the 2-mode matrix of patents versus classes can be very small since these matrices are sparse. During the decomposition, for example, VOSviewer saves files with fewer decimals than the cosine values so that these values are rounded to zero. This inflates the modularity and generates small clusters.
In order to avoid this effect, we multiplied all values by 1000. For the global map, this makes no difference in the case of cosine values and hardly any difference for a map based on Jaccard values; but the larger values improve the decomposition because the additional zeros otherwise increase the number of small clusters. However, the larger values can no longer be used for the distance measurement because they can be larger than one. For this reason, we use the cosine between aggregated citations among classes as the proximity measure in the routines about portfolio management.[5]


### Portfolios

Overlays in maps can be used for portfolio management by science-policy makers and R & D management. These maps have different characteristics and colors, making it easier for us to cluster and classify. In addition, difference maps can be used to compare the portfolios of different analysis units.[5]


## REFERENCES
[1] Patent Database Comparison: Everything You Need to Know (2019). [Online] Available at: https://www.upcounsel.com/patent-database-comparison

[2] Ragıp Emre Beyin,PATENT ARAŞTIRMA STRATEJİLERİNİN KALİTESİNİN GELİŞTİRİLMESİ (2008). [Online] Available at: http://www.teknolojitransferi.gov.tr/TeknolojiTransferPlatformu/resources/temp/153B4A72-2DC1-4A9C-BD39-38C8E6275701.pdf;jsessionid=F3EC7CA28BC67BA9DE434898237B06E5

[3] Ragıp Emre Beyin,PATENT ARAŞTIRMA STRATEJİLERİNİN KALİTESİNİN GELİŞTİRİLMESİ (2008). [Online] Available at: http://www.teknolojitransferi.gov.tr/TeknolojiTransferPlatformu/resources/temp/153B4A72-2DC1-4A9C-BD39-38C8E6275701.pdf;jsessionid=F3EC7CA28BC67BA9DE434898237B06E5

[4] 2017 SINIFLANDIRMA LİSTESİ(2017)[Online] Available at: https://www.turkpatent.gov.tr/TURKPATENT/commonContent/MClassification/

[5] Mapping patent classifications: portfolio and statistical analysis, and the comparison of strengths and weaknesses [Online] Available at: https://link.springer.com/article/10.1007/s11192-017-2449-0

[6]Patent Database Comparison: Everything You Need to Know
[Online] Available at: https://www.upcounsel.com/patent-database-comparison













