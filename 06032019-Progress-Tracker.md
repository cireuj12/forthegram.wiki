## High Level Concerns:
* Database diagram on https://dbdiagram.io/home
* <del>Address Sample State after fixing AuthRoutes</del>
* AWS for photos
* Optimize CSS code and remove superfluous code. Clean up divs and other containers

### 5/29/2019 Updates:

* <del>Need to finalize state and issues regarding state</del> **Finished as of 5/29/2019**
* Need to finalize frontend and backend routes and receive PM Review
* <del>Need to finish backend auth - last leftoff at sessions in api folder</del> **Finished as of 5/29/2019**
* Need to style front end auth splash page
* <del>Unable to push into git due to `merge conflict in app/assets/javascript/bundle.js`</del> **Finished as of 5/30/2019 morning

### Database adds:
* <del>Need to add a fullname(optional - no constraint needed) to db/schema</del> **Finished 5/29/2019**

### Code Deficiencies as of 5/29/2019:

* <del>There is no RECEIVE_SESSION_ERRORS</del> **Finished 5/29/2019**
* <del>The session object should be an array?</del> **Finished 5/29/2019**
* Need to add a ternary to remove signup-form after succesfully logging in - data does post, but form is retained along with the user information
  * Even after logging out, the signup and login form is retained and viewable with user info filled in.

### 5/31/2019 Updates:
* The sign up container that is currently in the `splash` page is being rendered even after the user goes to the login or signup route
* Need a true `splash` page - currently the html rendering(component) and the css design is living in a Greeting Container
* Need a new component that is rendered on the root page that shows the true welcome page 
* A new component that is rendered on the root page when the user logs in to see the nav bar and his feed
* Need to render the proper errors for UserAuth. Whether it be invalid credentials or invalid data types.
* Remove unnecessary css formatting in welcome page that either exists in parent div or is neccesary in child div

### 5/31/2019 EOD Updates:
* Styled the login and splash-signin pages
* Started the Nav Bar
* Need to start photo logic
* Consider how to use AWS for photos

### 6/1/2019 Updates:
* Migrated Post table into schema
  * Set up Post Model associations
  * Set up Posts Controller with create/show/index and corresponding views for show and index
  * Set up frontend calls
    * Started post_api_util, need to finish actions, reducers and adjust state and entities

### 6/3/2019 Updates
* Photos in AWS

