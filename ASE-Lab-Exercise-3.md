This lab is to make a single page application using bootstrap with SignUp, Login and Home pages.
Path routing is implemented in the following example. There are 3 routes
1.	/login
2.	/register
3.	/home

[Youtube video](https://youtu.be/nH3BsuzoR7U)

Working:

	For this form I have used the Angular Reactive forms.With Reactive Form Group and Form Controls implemented the validations for the register page.
	By using the reactive forms we can do validations easily i.e for email validation for plain javascript we need to use regex expression to check whether it is valid or not but in reactive form we can check that easily.
	For password field we can place a check with minimum characters validation.
	For displaying the errors we used the bootstrap alerts.
	On successful validation of the pages it will redirect to login page which is done with the help of a router.navigate function. 

![](https://github.com/sm3mb/ASE-Lab-3/blob/master/screenshots/register%20page.png)
![](https://github.com/sm3mb/ASE-Lab-3/blob/master/screenshots/Register%20validation.png)
![](https://github.com/sm3mb/ASE-Lab-3/blob/master/screenshots/User%20already%20Exist.png)

	In the above screenshot we are displaying a error with UserName already exists. This is done by all the keys of the local storage and checking the entered username with the help of include function.
	If that returns true then displaying the error message with UserName already exist.

![](https://github.com/sm3mb/ASE-Lab-3/blob/master/screenshots/Login%20Page.png)
![](https://github.com/sm3mb/ASE-Lab-3/blob/master/screenshots/Login%20Password%20error.png)
![](https://github.com/sm3mb/ASE-Lab-3/blob/master/screenshots/Invalid%20credentials.png)

	In Login page once the user entered the details we are retrieving the data from local storage.
	If the data is null ie. there is no user with that username and displaying the below error message with No User Found.
	If we have the data with the entered username then we are comparing the entered password with the stored password.
	Both are matched then navigating user to the home page if not displaying error with invalid credentials.  

![](https://github.com/sm3mb/ASE-Lab-3/blob/master/screenshots/home.png)
![](https://github.com/sm3mb/ASE-Lab-3/blob/master/screenshots/result.png)

	On entering the recipe name we are making a service call that will fetch the data of the entered recipe and on success we are displaying a Serving Weight in Grams, Proteins and Calories.

