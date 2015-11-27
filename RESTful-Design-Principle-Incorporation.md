We have the following resources: 

1. /v1/restaurants/
* GET: returns list of happy hour restaurants
* POST: inserts a new happy hour restaurant
* PUT: can’t do that, returns 400 bad request error
* DELETE: can’t do that, returns 400 bad request error

2. /v1/restaurants/<restaurant>/
* GET: returns information about specified restaurant (specified by id)
* POST: can’t do that, returns 400 bad request error
* PUT: edits attributes of specified restaurant
* DELETE: deletes specified restaurant

3. /v1/favorites/user/<user>/
* GET: returns list of favorite happy hour restaurants saved by specified user
* POST: inserts a new favorite happy hour restaurant for specified user
* PUT: can’t do that, returns 400 bad request error
* DELETE: can’t do that, returns 400 bad request error

4. /v1/favorites/user/<user>/restaurant/<restaurant>/
* GET: returns information about specified restaurant of specified user
* POST: can’t do that, returns 400 bad request error
* PUT: can’t do that, returns 400 bad request error
* DELETE: deletes specified restaurant of specified user

We use these RESTful APIs to post new data to the database, to make get requests and retrieve data from the database, and to delete data from the database. Resources only support GET/POST/PUT/DELETE requests. These resources are accessed via requests both from backend and frontend of the web application. For instance, in the backend, we make post requests to add restaurants to the database and to filter away invalid restaurant data. In the front end, we make get requests to retrieve and add data about restaurants and user’s favorite restaurants. We also make post and delete requests to delete favorite restaurants. 
