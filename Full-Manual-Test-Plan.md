> [EPIC 1] User Story: As an admin, I want to see the updated parsed data in table format so that I can review it before publishing;

* Navigate to <webapp_url>/happy-hour-restaurants/
* Scroll through table on right hand side and check to see that data is placed in correct columns. 
* Make sure that rating on the table is sorted in descending order. 
* Navigate to <webapp_url>/login/admin and login as: username: mochiolive_admin, password: m0chi0live
* Make sure that you are redirected to admin dashboard page. 
* Make sure table with list of restaurants and corresponding information is on the right hand side of the page. 
* Scroll down the table and note the following information: rating is sorted in descending order data is placed in the correct columns 

> [EPIC 1] User Story: As an admin, I want to be able to filter the parsed data so that I can remove invalid entries that have no restaurant names nor addresses. 

* Clicking the filter button on the admin dashboard will cause invalid entries (i.e. entries without a restaurant name or address) to be removed from the table in the admin view and the table in the web app homepage. 
* Clicking the filter button will only remove the invalid entries and not modify or remove the valid entries. 

> [EPIC 2] User Story: As an admin, I want a dashboard to import data periodically from the Yelp API so that I can make sure that our app has the most updated data for the users.

* Clicking on the button will cause redirect to intermediate page and then reload back to the admin page
* Clicking on the button will cause the data to be updated (it will add the new entry to the table that has no duplicate) - this does not cover having a modified single attribute. This case will create another entry
* Button is clickable and is available in admin page
* Button is not available in other page
* Clicking “Login as Admin”on the homepage will redirect the user to <webapp_url>/login/admin/ where the user can sign into the app as an admin using the admin username and password. 
* If the credentials are correct, then the user will be redirected to <webapp_url>/admin/dashboard/ where the admin will be able to see a table containing info of all the entries in the database and “update” and “filter” buttons.
* Verify that if the user does not have admin permission, then the user will not be directed to the <webapp_url>/admin/dashboard/ page even if the username/password combo is correct
* Upon clicking “Logout” from the admin page at <webapp_url>/admin/dashboard/, the admin is loggedout of the app and redirected back to the homepage at <webapp_url>/happy-hour-restaurants/
* If the admin username and password entered is incorrect, then the user will not be directed to the admin dashboard.
* If the user tries to access the admin dashboard by directly copying and paste the dashboard url into the address bar <webapp_url>/admin/dashboard/ while not logged in as admin, the dashboard url will redirect to the login page 

> [EPIC 3] As a user, I want to see happy hour locations in a table sorted by rating so that I can make a decision on which happy hour location to go to. 

* Navigate to <webapp_url>/happy-hour-restaurants/
* Scroll through table on right hand side and check to see that data is placed in correct columns. 
* Make sure that rating on the table is sorted in descending order. 
* Navigate to <webapp_url>/login/admin and login as: username: mochiolive_admin, password: m0chi0live
* Make sure that you are redirected to admin dashboard page. 
* Make sure table with list of restaurants and corresponding information is on the right hand side of the page. 
* Scroll down the table and note the following information: rating is sorted in descending order data is placed in the correct columns.

> [EPIC 3] User Story: As a user, I want to see happy hour locations on the part of map I'm currently viewing so that I can choose a restaurant I can go to. 

* Navigate to <webapp_url>/happy-hour-restaurants/
* Make sure map is on the right hand side of the page and is properly loaded and there are map markers. 
* Click on a map marker to show the pop up dialog.  
* Click on the map to take away the pop-up
* Click and drag on the map does not take away the pop-up
* Click on multiple pin, if we click on other pin while the pop-up is present, only newly clicked pop-up will be available
* Can close the pop-up by clicking on X button
* Re-clicking on the pin will close the pop-up
* Clicking on browser does not take away the pop-up
* Only clicking pin will show the pop-up
* Refresh the map and note that it is properly loaded centering on Vancouver. 
* Click on one of the clusters and note that it zooms in on location clicked. 
* Continue clicking on clusters until only marker(s)/pin(s) are in view. 
* Click on pin/marker and make sure pop-up appears. 

> [EPIC 3] User Story: As a registered user, I want to be able to save certain restaurants to a “favourite” page so that I can easily view my favourite restaurants.

* For the registered user happy hour page, click on any restaurant to view pop up.
* Verify that a “Favorite” button exist in the pop up. 
* Verify that user can successfully add a happy hour restaurant as a “Favourite” through the click of the “Favorite” button.
* Upon clicking the “Favorite button”, the button should grey out in color and a check mark is shown to indicate the successful adding of the restaurant into the Favorites page. 
* On the top, click on “Favorite” tab, and user should see a new page that is their favorites page. 
* Verify that the newly favourited restaurant is added onto the favourites personal page.
* After clicking favourite button, the button colour will change and show it is currently saved as favourite.
* Verify that re-clicking the button will remove the restaurant from the favourites page and update the button status and change colour back (clicking button once more will add it to favourites again).
* Verify that the list and data of favourite restaurants persist after logging-out and logging-back. 
* Click on any row of data in the favorites page, a drop down should appear that allows user to unfavorite the restaurant and also view restaurant on map. 
* Verify that by clicking the “Unfavorite” button and do a page refresh, the restaurant would not be in the list anymore. Check the Favorite button back on the happy hour page in the pop up in the map, it should return to the original state that indicates that it can be added to a Favorite page. 
* Click on the “View on Map” button and verify that a map shows up and it presents user with two points- user’s location and the restaurant location. 
* Click on the “Get Route” button and verify that a route is plotted from the user to the  restaurant. 
* Verify that if user did not add any restaurants as their favorite, then their personal favorite page would have a message telling them that they do not have any restaurants marked as favorites.

> [EPIC 4] User Story: As a user, I want the option to be able to log in using Twitter account so that I do not have to create a new account in the web application.

* Navigate to MochiOlive Happy Hour homepage. 
* Make sure that there is a Twitter login button.
* Click on the Twitter login button. 
* Verify that user can login successfully with their twitter account
* If the information is invalid, it will show login error and prompt login again. 
* Verify that login is successful if user is redirected to the main happy hour page at that will display “Thank you for signing in with twitter account [insert twitter handle]” message. 
* On the main happy hour page, user should be able to see and click a logout button.
* Upon clicking the “logout” button will display a message to the user that says “successfully logged out” and the user needs to log-in again to go to the guest page. 

> [EPIC 4] User Story: As a user, I want to be able to tweet about the happy hour restaurants so that I can share my experience with my followers.

* For any of the guest, registered user, twitter user (except Admin) happy hour pages, click on any restaurant to view pop up.
* Verify that a “Tweet my experience” button exist in the pop up. 
* Verify that that button is clickable and upon clicking, it should open the tweet dialog that allows user to share their experience about that particular restaurant. 
* Upon tweeting the message, user should receive a success message and return back to the same happy hour page. 
* Verify that successful tweet visible on their(user) twitter page.
* Verify that the same process works on another restaurant, except that the tweet dialog message would be specific to that restaurant as well. 

> [EPIC 5] User Story: As a new user, I want to be able to register an account with the app so that I can use the favourite option available for registered users(refer to epic 3).

* User story register new account
* Verify that there is a form with input fields for the new user to enter in an username, email, password, and confirm the entered password
* Verify that if the user leaves one of the fields blank, the form will display ‘this field is required’ will be displayed at the top of the missing field
* Verify that if the user enters in a username that contains an invalid character, the error message ‘Enter a valid username. This value may contain only letters, numbers and @/./+/-/_ character’ is displayed
* Verify that if the user enters an invalid email address, the error message ‘Enter a valid email address.’ is displayed. 
* Verify that if the user enters in a non-matching password between the confirm password field and password field, the error message ‘Your passwords do not match’ is displayed
* Verify that if the user enters in a username that is already taken the error message ‘A user with that username already exists’. 
* Verify that if the user enters in a username that is not taken and all the fields are valid, then the user is taken to a page that says “Register Success”
* Verify that if the user enters in the correct username and password credentials (that he or she registered with) in the login page, the user will be taken to the Happy Hour Restaurants page where the user will be able to see the username at the top right hand of the navbar 

> [EPIC 5] User Story: As a registered user, I want my log in details and activity to be secure and not be shared to others so that I can keep my own personal information private.

* Verify that if the user enters in a username or password that is not registered or a wrong username and password combination, the error message ‘Please enter a correct username and password. Note that both fields may be case-sensitive’ is displayed at the top 
* Verify that if the user enters in the correct username and password combination, the user will be taken to the Happy Hour Restaurants page where the user will be able to see the username at the top right hand of the navbar and the list of Happy Hour restaurants on the left side and the map of Happy Hour restaurants on the right.
* Verify that the logout button is on the top right side in the nav bar. Upon clicking the Logout button, the user will be taken to a page that says “logout success”.

> [EPIC 5] User story: As a user, I want to be able to see a route on the map to the restaurant of my choice so that I know how to get to the restaurant.

* When we click the marker, the infowindow will appear and the infowindow will have plot direction (as signed in as a guest, logged user)
* The pop up to ask user location will appear when we go to the map page
* If the user allows, the yellow marker will appear on user location
* If the user does not allow, the yellow marker will not appear
* If the user asks to plot the direction from the button in infowindow, and the yellow marker is not present. The page will show a message indicating that the current location has not been set.
* If the user asks to plot the direction and yellow marker is present, the plot direction will plot the route from our user location to the happy hour restaurant location 
* When the user re-clicks plot the direction button (when it is displaying route already in the map) the route will disappear
* When the user clicks on different marker after the user plots the direction for the other restaurant, the route will no longer be displayed.
