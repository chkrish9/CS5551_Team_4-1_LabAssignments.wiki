# Lab_2: 

# Task 1: Android app with one Machine learning API and one smartphone hardware.

# Task 2: An Ionic app with two web services, one should be machine learning and at least one Cordova plugin. 

**Name:** Murali Krishna Sai Chukka.

**Class Id:** 09

**Partner Name:** Rupesh Sai Ram Doddala.

**Partner Class Id:** 10

**Partner Name:** Tejaswi Ayyadapu.

**Partner Class Id:** 03

## Objective :  

**Task 1:** To design an android app with one Machine learning API and one smartphone hardware.

**Task 2:** To design an Ionic app with two web services, one should be machine learning and at least one Cordova plugin.

## Approach : 

**Task 1:** We are using IBM Watson Vision API as Machine learning and Camera as smartphone hardware. we used firebase for Login and Registration.

**Task 2:** We are using Azure face API as machine learning and Youtube API as other services. We use Camera, QR Scanner and Youtube Player Cordova plugins. We wrote test cases for all components.

## Modules : 

**Task 1:**

1. Login.

2. Register.

3. Home.

4. User details.

**Task 2:**

1. Login.

2. Home.

3. QRCode.

4. Video Search.

## Wiki url : 

https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/wiki/Lab_2

## Source code : 

https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/tree/master/Lab_2

## Demo : 

**Task 1:**

https://youtu.be/Srtr6IRBaP4

**Task 2:**

https://youtu.be/VjUM6WVWTMs

## Screen shots:

### Task 1: 

**1. Login :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/1.Android_Login.jpeg "")

**2. Register:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/2.Android_Register.jpeg "")

**3. Home:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/3.Android_Home.jpeg "")

**4. User details:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/4.Android_Userdetails.jpeg "")

### Task 2: 

**1. Login:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/1.Ionic_Login.jpeg "")

**2. Home:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/2.Ionic_Home.jpeg "")

**3. QrCode:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/3.Ionic_QrCode.jpeg "")

**4. Video Search:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/4.Ionic_VideoSearch.jpeg "")

## Code Explanation:

### Task 1: 

**1. Login:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/1.Android_Code_Login.PNG "")

In this login page, we used SignInWithEmailAndPassword in FirebaseAuth and passing email, password to it. Once it is a success we are navigating to the home page else we are displaying the error.

**2. Register:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/2.Android_Code_Register.PNG "")

In this register page, we used CreateUserWithEmailAndPassword in FirebaseAuth and passing email, password to it. Once it is a success we are navigating to the login page.

**3. Home Observable:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/3.Android_Code_Home_Observable.PNG "")

In this homepage, inside on create method we are creating observable which will call after taking the photo. In this observable, we are setting classifier as default so that it will analyze all the images.    

**4. Home Camera:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/4.Android_Code_Home_Camera.PNG "")

After taking the photo, we are saving the photo inside local storage. After that, we are calling the getResults method in which we subscribe to the observable. Once we subscribe the observable inside the oncreate method will call in this we are converting the image into the input stream then we are calling IBM Watson vision API. 

**5. Results:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/5.Android_Code_Home_Result.PNG "")

In the OnSuccess method of subscribe method, we are taking that results then we are iterating them and displaying inside label.

**6. Saving User details:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/7.Android_Code_User_Save.PNG "")

In Save method, we are taking the user details then we are setting the value inside Firebase User details instance.


**7. Get User details:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/6.Android_Code_User_GetUser.PNG "")

In on Create method, we are querying the results of user details and filling the inputs.

### Task 2:

**1. Login Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/1.Ionic_Code_Login.PNG "")

In this login page, we used SignInWithEmailAndPassword in FirebaseAuth and passing email, password to it. Once it is a success we are navigating to the home page else we are displaying the error.

**2. Register Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/2.Ionic_Code_Register.PNG "")

In this register page, we used CreateUserWithEmailAndPassword in FirebaseAuth and passing email, password to it. Once it is a success we are navigating to the login page.

**3. Home Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/3.Ionic_Code_Home.PNG "")

In take photo method, we are taking the image and saving the image inside firebase storage. After successfully store then we are getting that download URL and passing it to the getResult method by passing download URL. In this getResult method, we are passing the download URL to Azure Face API and getting the results(Gender and age). Once we got the results we are displaying the results. 

**4. QR Code:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/4.Ionic_Code_QrCode.PNG "")

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/5.Ionic_Code_Qrcode_display.PNG "")

In generate code method, we are taking the input values and set to scanned code. This scanned code is passed to an ngx-qrcode component which will display the method. In the Scan code method, we are taking the result from the barcode scanner and display the result.  

**5. Video Search:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/6.Ionic_Code_VideoSearch.PNG "")

In this search method, we are taking the inputted value and call the youtube API. Once we got the result, we are storing the results inside results which will iterate in HTML. Once the user clicks on any image then we are calling the playVideo method with videoId. In this method, we are using Cordova youtube plugin to play the video. 

**6. Test Cases:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/1.Ionic_Test_Cases.PNG "")

We wrote test cases for all the pages Login, Home, QrCode, video search and App pages. Total 5 test cases which are successfully executed.

## Zenhub :

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/1.Zenhub.PNG "")

## Milestones : 

**Milestone 1:**

**Task 1:**

1. Login.

2. Registration.

**Task 2:**

1. Initial setup.

2. Login.
 
![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/1.Lab_2-M_1.PNG "M1")

**Milestone 2:**

**Task 1:**

1. Home.

2. User details.

**Task 2:**

1. Registration.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/2.Lab_2-M_2.PNG "M2")

**Milestone 3:**

**Task 2:**

1. Web Service 1.

2. Web Service 2 (QR code and Video search).

3. Test cases.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/3.Lab_2-M_3.PNG "M3")

## Contribution : 

### Murali : 

**Modules worked :**

**Task 1:**

1.Registration.

2.Home.

**Task 2:**

1. Web Service 1.

2. Test cases.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/1.Murali_Lab_2.PNG "")

### Rupesh : 

**Modules worked :**

**Task 1:**

1.Login.

2.User details.

**Task 2:**

1. Web Service 2 (QR code and Video search).

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/2.Rupesh_Lab_2.PNG "")

### Tejaswi: (Joined Team recently)

**Modules worked:**

**Task 2:**

1. Initial set up.

2. Login.

1. Web Service 2 (QR code and Video search).

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_2/documentation/3.Teja_Lab_2.PNG "")

## Refernces: 

https://www.ibm.com/watson/developercloud/visual-recognition/api/v3/curl.html?curl

https://docs.microsoft.com/en-us/azure/cognitive-services/face/quickstarts/javascript

https://developers.google.com/identity/protocols/OAuth2UserAgent

https://ionicframework.com/docs/native/barcode-scanner/

https://ionicframework.com/docs/native/camera/

https://ionicframework.com/docs/native/youtube-video-player/


## Conclusion:

In this lab, we learned about Machine learning with Android and Ionic. We also learned how to use native libraries in Ionic.

***

<h2 align="center">Thank you</h2
