**User Story 1a & 3b**
* Navigate to <webapp_url>/happy-hour-restaurants/
* Scroll through table on right hand side and check to see that data is placed in correct columns. 
* Make sure that rating on the table is sorted in descending order. 
* Navigate to <webapp_url>/login/admin and login as: username: mochiolive_admin, password: m0chi0live
* Make sure that you are redirected to admin dashboard page. 
* Make sure table with list of restaurants and corresponding information is on the right hand side of the page. 
* Scroll down the table and note the following information: rating is sorted in descending order data is placed in the correct columns 

**User Story 1b**
* Clicking the filter button on the admin dashboard will cause invalid entries (i.e. entries without a restaurant name or address) to be removed from the table in the admin view and the table in the web app homepage. 
* Clicking the filter button will only remove the invalid entries and not modify or remove the valid entries. 

**User Story 2a**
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

**User Story 3a**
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
