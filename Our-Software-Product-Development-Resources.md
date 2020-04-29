# Visual Studio Code Setup

We used it for code development environment.

![page1](https://user-images.githubusercontent.com/48414530/80651265-48cb0b00-8a7e-11ea-8e79-65b6e8368c68.png)

![page2](https://user-images.githubusercontent.com/48414530/80651284-52547300-8a7e-11ea-95e4-b3c03bd94781.png)

![page3](https://user-images.githubusercontent.com/48414530/80651295-57192700-8a7e-11ea-803c-ea3a849b5045.png)

![page4](https://user-images.githubusercontent.com/48414530/80651308-5da79e80-8a7e-11ea-8d56-3817b71baafe.png)

![page5](https://user-images.githubusercontent.com/48414530/80651309-5e403500-8a7e-11ea-87a3-ff12ad2fa8c3.png)

![page6](https://user-images.githubusercontent.com/48414530/80651310-5ed8cb80-8a7e-11ea-9938-e631c136a700.png)

![page7](https://user-images.githubusercontent.com/48414530/80651326-68faca00-8a7e-11ea-87b5-5687f38c4a66.png)

![page8](https://user-images.githubusercontent.com/48414530/80651329-69936080-8a7e-11ea-92f5-b75f89a1c3bf.png)

![page9](https://user-images.githubusercontent.com/48414530/80651330-69936080-8a7e-11ea-9195-ab872733f29d.png)





## Django Integration

To use Django, you must first have Python installed on your computer. (When you say Install Python in your web browser, you will see its own page.)

We did the Django installation with the help of pip.

![page10](https://user-images.githubusercontent.com/48414530/80651451-9cd5ef80-8a7e-11ea-8060-8547faf23ee5.png)
 

To test the setup to cmd:

![page11](https://user-images.githubusercontent.com/48414530/80651456-9d6e8600-8a7e-11ea-8e50-e3dabff1d9db.png)

![page12](https://user-images.githubusercontent.com/48414530/80651457-9e071c80-8a7e-11ea-98e2-039ab9670a39.png)

![page13](https://user-images.githubusercontent.com/48414530/80651459-9e071c80-8a7e-11ea-9120-13aaf7c11902.png)


If you have printed this way, you have done a correct installation.

## At the project development stage:

We had to install many add-on packages. We have installed 'djongo' for the Mongodb connection.



# MongoDB Setup

## Step 1 — Download the MongoDB MSI Installer Package

![res1](https://user-images.githubusercontent.com/48414530/80651695-0e15a280-8a7f-11ea-95ef-125ab79e9478.png)

## Step 2 — Install MongoDB with the Installation Wizard

![res2](https://user-images.githubusercontent.com/48414530/80651697-0eae3900-8a7f-11ea-9771-be7ef86c7bc0.png)

![res3](https://user-images.githubusercontent.com/48414530/80651700-0f46cf80-8a7f-11ea-8a35-7daed13014e3.png)

![res4](https://user-images.githubusercontent.com/48414530/80651701-0f46cf80-8a7f-11ea-9d36-8dfc8f1d2cf6.png)

![res5](https://user-images.githubusercontent.com/48414530/80651702-0fdf6600-8a7f-11ea-9715-c730d189090b.png)

![res6](https://user-images.githubusercontent.com/48414530/80651703-0fdf6600-8a7f-11ea-80c2-3fd771ced301.png)

## Step 3— Command Screen Operations

* On the Command prompt screen cd C: \ Program Files \ MongoDB \ Server \ 4.0 \ bin Write the command on the screen and go to the relevant directory and run the service with the keyword mongod.

* If you want to run when you type mongod on the screen instead of going to the same directory and running every service run. You need to add environment variables as paths. Adding to Environment Variables and Adding a Database Folder In order for the server to stand up in any directory on the command screen, we need to add the directory where the server is located as a path.

** Click the Environment Variables button on the bottom right of this screen to go to the next screen.

![page1](https://user-images.githubusercontent.com/48414530/80652128-f8ed4380-8a7f-11ea-87f6-b34ae9b7b320.png)

** In this screen, go to the editing screen by saying Path to the Edit tab from the User variables for section.

![page2](https://user-images.githubusercontent.com/48414530/80652130-f985da00-8a7f-11ea-8ab0-d0e1c5653ab3.png)

** Add the C: \ Program Files \ MongoDB \ Server \ 4.0 \ bin file path to the tab opened by clicking the New button on this screen. And click the arrow buttons to make the screens close.

![page3](https://user-images.githubusercontent.com/48414530/80652131-f985da00-8a7f-11ea-85be-33c634736791.png)


Now, when you say mongod in the command window that opens, the service will work.

