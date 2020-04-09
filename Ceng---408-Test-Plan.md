# Table Of Content

# 1. INTRODUCTION	

## 1.1 Version Control	

## 1.2 Overview	

## 1.3 Scope	

## 1.4 Terminology	

# 2.FEATURES TO BE TESTED	

## 2.1 Graphical User Interface (GUI )	

### 2.1.1 Web Site Interface	

### 2.1.1.1 Adding a Patent (AP)
	
### 2.1.1.2 Patent Comparison (PC)
	
### 2.1.1.3 Patent Result (PR)	

# 3. FEATURES NOT TO BE TESTED	

# 4. ITEM PASS/FAIL CRITERIA	

* Exit Criteria	

# 5. REFERENCES	

# 6. TEST DESIGN SPECIFICATIONS	

## 6.1 Graphical User Interface (GUI)	

### 6.1.1 Subfeatures to be tested	

### 6.1.1.1 Useful_Information Button(GUI_Info)	

### 6.1.1.2 User Login Button (GUI_UserLog)	

### 6.1.1.3 Guest Login Button(GUI_GuesstLog)	

### 6.1.1.4 See_Old_Reports Button(GUI_SeeRep)	

### 6.1.1.5  Make_New_Comparison Button (GUI_NewComp)	

### 6.1.1.6  Yes_Patent Button(GUI_Yespat)	

### 6.1.1.7 No_Patent Button(GUI_Nopat)	

### 6.1.1.8 Save_Info Button(GUI_Save)	

### 6.1.1.9 Exit_Button(GUI_Ex)	

### 6.1.1.10 Admin Login (GUI.ADLG)	

### 6.1.1.11 Admin Control  (GUI.ADC_ADDQ)
	
### 6.1.1.12 Admin Control Delete Patent (GUI.ADC_DELQ)	

### 6.1.1.13 Admin Control Update Patent(GUI.ADC_UPDQ)	


### 6.1.2 Test Cases	

 * GUI_Info	
 * GUI_UserLog	
 * GUI_GuesstLog	
 * GUI_SeeRep	
 * GUI_NewComp	
 * GUI_Yespat	
 * GUI_Nopat	
 * GUI_Save	
 * GUI_Ex	
 * GUI.ADLG	
 * GUI.ADC_ADDQ	
 * GUI.ADC_DELQ	
 * GUI.ADC_UPDQ	

## 6.2 WebSite Interface	

### 6.2.1 Subfeatures to be tested
	
### 6.2.1.1 Adding a Patent (AP)
	
### 6.2.1.2 Patent Comparison (PC)	

### 6.2.1.3 Patent Result (PR)	

### 6.2.2  Test Cases
	
# 7. DETAILED TEST CASES
	
* 7.1   AP.AD.01

* 7.2   AP.GT.01
	
* 7.3   PC.AD.01	

* 7.4   PC.GT.01
	
* 7.5   PR.AD.01
	
* 7.6    PR.GT.01
	


# 1.INTRODUCTION

## 1.1 Version Control

![Ekran Görüntüsü (23)](https://user-images.githubusercontent.com/48414530/77155442-8ff0d400-6aae-11ea-955f-41e919cfe837.png)

## 1.2 Overview

During the testing phase of our project, the efficiency of our patent benchmarking system will be tested. At the end of this test, we aim to show how reliable our project is and how useful it is.

## 1.3 Scope

The efficiency of our project will be determined within the scope of this document. Briefly, it covers the subjects on which our project has been tested. These topics

* General Analysis of Patents
* Similarity Rates
* Sequencing Speed ​​of Similar Patents

## 1.4 Terminology

![Ekran Görüntüsü (24)](https://user-images.githubusercontent.com/48414530/77155690-f7a71f00-6aae-11ea-9182-0fdd5e44c78f.png)

# 2.FEATURES TO BE TESTED

We aim to test every detail in our system. Our patent insertion system, our patent similarity system an finally we will test our system of presenting similar patents.

## 2.1 Graphical User Interface (GUI ) 
	
In the project, it is for the graphical user interface. The GUI section is divided into three 		sections: Main Menu, user panel and button. Each part of the GUI also includes smaller parts. 	GUI section, button, panel, text etc. It includes testing the functions of the GUI components 		used in the project, such as.

### 2.1.1 Web Site Interface

There will be a button on the website with links and articles that will be useful for understanding the patent content. It will be checked whether these buttons are oriented correctly. The user will enter their information in order to use our application. It will be tested whether this information is correctly recorded in the database.

### 2.1.1.1 Adding a Patent (AP) 

In this section, the user will enter the patent content. There are 2 types of users. Users will 	save the invention contents to the system. We will check that the patent data registered by our users to the system will be recorded correctly.

###     2.1.1.2 Patent Comparison (PC)  

In this section, we will test the system that allows users to compare the patent files with other patent contents in the system and test the similarity given to the screen.

### 	2.1.1.3 Patent Result (PR)
                   
In this section, we will test the patents listed for our user.

# 3. FEATURES NOT TO BE TESTED

We will determine the criteria for the patent comparison algorithm ourselves. These criteria may vary from person to person, so we cannot test the accuracy of the similarity rate.

# 4. ITEM PASS/FAIL CRITERIA

* Item Pass

In order to accept that our application is successful, the components in our system must work synchronously.
All three components in our system (patent insertion, patent comparison, patent result) should work flawlessly.

* Fail Criteria

In order for our system to be considered unsuccessful, our patent addition, patent comparison and patent result display components should not work effectively.

## Exit Criteria

* 100% Test scenarios all worked effectively.
* 60% Patent addition and patent comparison components worked effectively on the system.
* 0% No components we have prepared in our system have worked.

# 5. REFERENCES

* https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Design-Document(SDD)
* https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Patent-Comparison-System/wiki/Software-Requirements-Specifications(SRS)

# 6. TEST DESIGN SPECIFICATIONS

## 6.1 Graphical User Interface (GUI)
        
### 6.1.1 Subfeatures to be tested

### 6.1.1.1 Useful_Information Button(GUI_Info)
                       
User can access detailed information about the patent by using this button.

### 6.1.1.2 User Login Button (GUI_UserLog)

The user must login to the system by entering the password in order to use the system.

###  6.1.1.3 Guest Login Button(GUI_GuesstLog)

Users who want to use the application as a guest can use this button

### 6.1.1.4 See_Old_Reports Button(GUI_SeeRep)

Member users can use this button to see all the results of their comparison.

### 6.1.1.5  Make_New_Comparison Button (GUI_NewComp)

All users can use this button to compare their patents.

### 6.1.1.6  Yes_Patent Button(GUI_Yespat)

User will use this button if he/she patent owner

### 6.1.1.7 No_Patent Button(GUI_Nopat)

If the user is not a patent holder, he/she will use this button

### 6.1.1.8 Save_Info Button(GUI_Save)

The user will use this button after entering the data to be entered. The data is saved to the database.

### 6.1.1.9 Exit_Button(GUI_Ex)

Participant can close the application with selecting “Exit” button.

### 6.1.1.10 Admin Login (GUI.ADLG) 

Admin have to login to the system by entering password for being able to change patent.

###  6.1.1.11 Admin Control  (GUI.ADC_ADDQ) 

Administrators can check the patent contents by entering the system.

###  6.1.1.12 Admin Control Delete Patent (GUI.ADC_DELQ) 

Admins can delete patent from the system by entering the patent ID of the information from the information list.

###  6.1.1.13 Admin Control Update Patent(GUI.ADC_UPDQ) 

Admins can update patent from the system by entering the patent ID of the information from the information list.

### 6.1.2 Test Cases

Here list all the related test cases for this feature

![Ekran Görüntüsü (30)](https://user-images.githubusercontent.com/48414530/77157129-d0058600-6ab1-11ea-9657-70715772ed83.png)

![Ekran Görüntüsü (28)](https://user-images.githubusercontent.com/48414530/77156984-8c128100-6ab1-11ea-8c92-5761e1151b0b.png)

## 6.2 WebSite Interface

### 6.2.1 Subfeatures to be tested

### 6.2.1.1 Adding a Patent (AP) 

Our members can add patents to our system.

### 6.2.1.2 Patent Comparison (PC)  

Those who use it with the patent comparison system can make a patent comparison.

### 6.2.1.3 Patent Result (PR)

Users see the patent results they compare.

### 6.2.2  Test Cases

Here list all the related test cases for this feature


![Ekran Görüntüsü (32)](https://user-images.githubusercontent.com/48414530/77157344-32f71d00-6ab2-11ea-8294-95d5bebd165e.png)

# 7. DETAILED TEST CASES

## 7.1    AP.AD.01

![Ekran Görüntüsü (35)](https://user-images.githubusercontent.com/48414530/77157675-e233f400-6ab2-11ea-9c4f-6dff1559ff34.png)

![Ekran Görüntüsü (36)](https://user-images.githubusercontent.com/48414530/77157696-ed871f80-6ab2-11ea-8b05-3187130d149a.png)

## 7.2    AP.GT.01

![Ekran Görüntüsü (37)](https://user-images.githubusercontent.com/48414530/77157854-3d65e680-6ab3-11ea-85e3-173cc97ce1fa.png)

![Ekran Görüntüsü (38)](https://user-images.githubusercontent.com/48414530/77157858-3fc84080-6ab3-11ea-8113-bf124a8f504f.png)

## 7.3    PC.AD.01

![Ekran Görüntüsü (40)](https://user-images.githubusercontent.com/48414530/77158034-946bbb80-6ab3-11ea-836f-6f24c77fd0b8.png)

![Ekran Görüntüsü (41)](https://user-images.githubusercontent.com/48414530/77158041-9766ac00-6ab3-11ea-8874-9587cda10f27.png)

## 7.4    PC.GT.01

![Ekran Görüntüsü (45)](https://user-images.githubusercontent.com/48414530/77158203-deed3800-6ab3-11ea-9f9c-b90f5d56b18f.png)

![Ekran Görüntüsü (46)](https://user-images.githubusercontent.com/48414530/77158211-e1e82880-6ab3-11ea-92ad-cc4b443a0c4c.png)

## 7.5    PR.AD.01

![Ekran Görüntüsü (47)](https://user-images.githubusercontent.com/48414530/77158379-3c818480-6ab4-11ea-832e-3756c803510f.png)

![Ekran Görüntüsü (48)](https://user-images.githubusercontent.com/48414530/77158384-3f7c7500-6ab4-11ea-8289-9c28221ff61c.png)

## 7.6    PR.GT.01

![Ekran Görüntüsü (49)](https://user-images.githubusercontent.com/48414530/77158513-85d1d400-6ab4-11ea-8bf5-4b8215fbe801.png)

![Ekran Görüntüsü (50)](https://user-images.githubusercontent.com/48414530/77158527-88342e00-6ab4-11ea-8684-64e6fcab7533.png)


















