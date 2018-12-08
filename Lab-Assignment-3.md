**Name:** Saketh Garuda
**Class ID:** 9
**Lab ID:** 16
**E-mail:** sg7kf@mail.umkc.edu

# Introduction

This assignment gives us an idea of how to work with API's and Android studio. Building native android applications using Android Studio and visualizing them in D3.js.

# Objective

Task1:Twitter friends visualization

* Get the twitter friends list using Twitter API (https://developer.twitter.com/en/docs/accounts-and-users/follow-search-get-users/overview). 

* Visualize them through D3.JS(use appropriate visualization e.g., bubble chart)You can use any API, need not to be Twitter.

Task2:Create a mobile application with the following requirements. The application should have good UI/UX.

* Include features such as login, signup, and social login

* After login, the application should display a welcome message with user details(e.g., username, gender, university, branch, profile image etc.). No limit on user details, you can use your creativity on this screen.

* It should have logout button

# Approaches/Methods

We’ve followed different approaches to building a good responsive D3.js for visualizing Twitter friends and android studio interface for output of mobile application. Intuitive design features are added to the mobile application and build for all types of users

# Workflow


## Twitter Visualization

![](https://github.com/sakiii999/Web-Cloud-Mobile/blob/master/Lab%20Assignment%203/twitter/Documentation/Visulization.PNG)

## API Key

![](https://github.com/sakiii999/Web-Cloud-Mobile/blob/master/Lab%20Assignment%203/twitter/Documentation/api%20key.PNG)

## Login Page

![](https://github.com/sakiii999/Web-Cloud-Mobile/blob/master/Lab%20Assignment%203/LoginApp/Documentation/20181102_172117_rmscr.jpg)

## Login Credentials

![](https://github.com/sakiii999/Web-Cloud-Mobile/blob/master/Lab%20Assignment%203/LoginApp/Documentation/20181102_172131_rmscr.jpg)

## Home Page with Details

![](https://github.com/sakiii999/Web-Cloud-Mobile/blob/master/Lab%20Assignment%203/LoginApp/Documentation/20181102_172247_rmscr.jpg)

## Register Page

![](https://github.com/sakiii999/Web-Cloud-Mobile/blob/master/Lab%20Assignment%203/LoginApp/Documentation/20181102_172309_rmscr.jpg)

## Register Page with Details

![](https://github.com/sakiii999/Web-Cloud-Mobile/blob/master/Lab%20Assignment%203/LoginApp/Documentation/20181102_172335_rmscr.jpg)

# Discussion

Used the Twitter API to get a user's friends list and display it with D3.js

This simple one page app contains a search bar and submit button:
After the user enters a screen name and presses the button, the friends (10) are displayed in a tree:
When one of the friend nodes is clicked, the API is called again and the friends appear in the tree:
And this process can keep on going ...

# YouTube Link

https://youtu.be/q3ONzkgFkRY
