# Lab_1: Create the Mashup Web application using Angular JS and Bootstrap framework.

**Name :** Murali Krishna Sai Chukka.

**Class Id :** 9

**Partner Name :** Rupesh Sai Ram Doddala.

**Partner Class Id :** 10

## UML diagram for School library.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/UML.jpg "")

## Objective :  

Create the Mashup Web application using Angular JS and Bootstrap framework.

## Approach : 

For creating Mashup web application we used multiple APIs, one is Google Knowledge Graph and other is Mapquest(Maps API). We used local storage as the database. We used oAuth 2.0 authentication for Facebook and Google + sign in. 

## Modules : 

1. Login.

2. Register.

3. Home.

4. Maps.

5. About.

6. User Details.

## Source code : 

https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/tree/master/Lab_1

## Demo : 

https://youtu.be/EGJwCvSsARA

## Screen shots:

### Web : 

**1. Web Login Page :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Web_Login.PNG "")

**2. Web RegisterPage:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Web_Register.PNG "")

**3. Web HomePage:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Web_Home.PNG "")

**4. Web Maps Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Web_Maps.PNG "")

**5. Web About Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Web_About.PNG "")

**6. Web Contact Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Web_Contact.PNG "")

**7. Web User Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Web_User.PNG "")

### Mobile:

**1. Mobile Login Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Mobile_Login.PNG "")

**2. Mobile Register Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Mobile_Register.PNG "")

**3. Mobile Home Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Mobile_Home.PNG "")

**4. Mobile Maps Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Mobile_Maps.PNG "")

**5. Mobile About Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Mobile_About.PNG "")

**6. Mobile Contact Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Mobile_Contact.PNG "")

**7. Mobile User Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Mobile_User.PNG "")

## Code Explanation : 

**login.js :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/code_login.PNG "")

On load of the login module, we initiate the facebook and google modules. Then when the user clicks on google or facebook, we are making oAuth request for a sign in. if the user is valid then it will return the user details like (name, email, image etc.,). Then we are storing the values in local storage. If the user tries the register via the registration page we do validation check and then we store it in local storage. When the user clicks on the logout we are removing the data from local storage. 

**home.js :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/code_home.PNG "")

In the home module, when the user clicks on the search after entering the input, We are making an HTTP get a request to the Google knowledge graph API and if the result found then we are updating the data. If the results not found we are displaying the No data found the message. When the user wants to upload profile image in the user details page, on change of the file input we are calling the imageUpload() method to read the data using FileReader and attach the image to the loggedIn user object and then store it in local storage. When the user tries to update the name or password, we are calling updateUser() method to find the logged in user form the user's object which is stored in local storage and then we update the details and set back to the local storage.

**maps.js :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/code_maps.PNG "")

In the Maps module, On page init we are calling the mapInit() method to initialize the google maps and set the default location. When the user enters the place and clicks on search, then it will call searchPlace() method in which we make an HTTP get a request to Mapquest API to get the Geolocation of the place. Once we the location details we update the google maps and move the marker to that location.  

## Code Quality : 

**login.js :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/login_page_jslint.PNG "")

**home.js :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/home_page_jslint.PNG "")

**maps.js :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/maps_page_jslint.PNG "")

## Zenhub :

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Zenhub.PNG "")

## Milestones : 

**Milestone 1:**

1. Login.

2. Registration.
 
![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Burndown-chart-1.PNG "M1")

**Milestone 2:**

1. Home.

2. About.

3. Contact.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Burndown-chart-2.PNG "M2")

**Milestone 3:**

1. Profile.

2. Maps.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Burndown-chart-3.PNG "M3")

## Contribution : 

### Murali : 

**Modules worked :**

1.Login.

2.Home.

3.Maps.

4.Profile.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Murali.PNG "")

### Rupesh : 

**Modules worked :**

1.Registration.

2.About.

3.Contact.

4.Login.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_LabAssignments/blob/master/Lab_1/documentation/Rupesh.PNG "")

## Refernces: 

https://developers.google.com/knowledge-graph/

https://developer.mapquest.com/user/me/apps

https://developers.google.com/identity/protocols/OAuth2UserAgent


## Conclusion:

In this lab, we learned about how zenhub works, how to call external APIs using $hhtp and Bootstrap framework for responsive design. 

***

<h2 align="center">Thank you</h2
