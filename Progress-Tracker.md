## High Level Concerns:
* Database diagram on https://dbdiagram.io/home
* <del>Address Sample State after fixing AuthRoutes</del>
* <del>AWS uploads for photos</del> **Finished and Live as of 6/4/2019**
* Optimize CSS and remove superfluous code. Clean up divs and other containers
* Incorporate icon images in AWS or assets instead of doing url references\
* Delete caption enforcement for posting photos?
* <del>When a picture is posted. Close Modal and Redirect to Root/Splash with the new posts showing up.</del>
* <del>Make Recent Posts show up first? </del>
* User n+1 queries
* Simplify Like Logic for CurrentUser
  * Liking Comments
* Deleting Comments
* **Nesting Comments Underneath Comments or Select and Render Comments for a post separately based on post_id**
 * **Child Index of Parent Index with formatting logic**
* Multiple photo uploads on a post and then scrolling through it
* Search bar

### 5/29/2019 Updates:

* <del>Need to finalize state and issues regarding state</del> **Finished as of 5/29/2019**
* <del>Need to finalize frontend and backend routes and receive PM Review</del>
* <del>Need to finish backend auth - last leftoff at sessions in api folder</del> **Finished as of 5/29/2019**
* <del>Need to style front end auth splash page</del>
* <del>Unable to push into git due to `merge conflict in app/assets/javascript/bundle.js`</del> **Finished as of 5/30/2019 morning

### Database adds:
* <del>Need to add a fullname(optional - no constraint needed) to db/schema</del> **Finished 5/29/2019**

### Code Deficiencies as of 5/29/2019:

* <del>There is no RECEIVE_SESSION_ERRORS</del> **Finished 5/29/2019**
* <del>The session object should be an array?</del> **Finished 5/29/2019**
* <del>Need to add a ternary to remove signup-form after succesfully logging in - data does post, but form is retained along with the user information</del>
  * <del>Even after logging out, the signup and login form is retained and viewable with user info filled in.</del>

### 5/31/2019 Updates:
* <del>The sign up container that is currently in the `splash` page is being rendered even after the user goes to the login or signup route</del>
* <del>Need a true `splash` page - currently the html rendering(component) and the css design is living in a Greeting Container</del>
* <del>Need a new component that is rendered on the root page that shows the true welcome page</del>
* <del>A new component that is rendered on the root page when the user logs in to see the nav bar and his feed</del>
* **Need to render the proper errors for UserAuth. Whether it be invalid credentials or invalid data types.**
* **Remove unnecessary css formatting in welcome page that either exists in parent div or is neccesary in child div**

### 5/31/2019 EOD Updates:
* Styled the login and splash-signin pages
* Started the Nav Bar
* Need to start photo logic
* <del>Consider how to use AWS for photos</del>

### 6/1/2019 Updates:
* Migrated Post table into schema
  * Set up Post Model associations
  * Set up Posts Controller with create/show/index and corresponding views for show and index
  * Set up frontend calls
    * Started post_api_util, need to finish actions, reducers and adjust state and entities

### 6/3/2019 Updates:
* <del>Posts implemented on backend and appearing on the state in the frontend</del>
* <del>Photos in AWS needed</del>
* Styling for footer needed
* <del>Styling for login page needed</del>


## ***Need to address error when signing up with a user that is already signed up***

### 6/4/2019 Updates:
* _**Photo container zoom-out on splash is an issue**_
* Navbar container zoom is an issue
* Displaying the username via the author_id on the post
  * <del>Need to pass in the author_id in the form as a MSP</del>
* <del>Going to create a modal for uploading photos</del> **This is Live on Heroku- photo uploads are stored
  * <del>The modal will generate the photo upload form</del>
  * <del>The form will be a react component that will take in a photo and a caption </del>
  * <del>The author_id will be based on the current user</del>
* Going to style/format the the index page
* Going to style/format the post-index-item 
* **react.development.js?72d0:188 Warning: Each child in a list should have a unique "key" prop.**
* Add a failure callback when the createPost API is not complete
* CURRENT_USER.POSTS?? and when is author_id required or not
* Set up components and then check corresponding backend/activestorage for deleting posts.
* Uploading a post with a blank photo should not hit the backend and cause errors
* <del>VALIDATIONS FOR ATTACHMENTS NEEDED</del>

### 6/5/2019 Updates:
* Need to address Auth MVP Issues
* Need to start comments backend and frontend implementation
  * Migrate
  * Set up Model, Routes, Controller and Views
  * Redux - Util, Action, Reducer
  * React - Components for Rendering Comments in PostIndexItem
* Is my Jbuilder for Post Index correct?
* Refreshing the Show Post Page Crashes it
  * There is an undefined post being rendered in the state.
* Backend for comments is live
* **Need to build frontend for comments**


### 6/6/2019 Updates:
* Styling changes:
  * Splash page
  * Nav Bar
  * PostIndexItem
* <del>Adds before EOD:
  * Post Show Page
    * Style it and make the reference actually correct.
    * Add ability to edit caption
  * Post Modal(three buttons) 
    * Button to (Show Edit)/Delete Post
    * Style it </del>
* <del>Able to reference username via author_id through associations in views</del>

### 6/7/2019 - 6/9/2019
* Fix splash landing page for zooming in and out
* Fix routes for show where post does not persist
* Show Page 
  * Edit Form
  * Delete button on show page and make sure it persists on the back end
* User Auth Errors - Styling, Rendering and pulling correct Errors
* MVP - Comments need to be added
* Understand routers and how to fix them
* Get Requests to AWS - optimize code. Refreshing the Index page should not generate too many get requests
* **Once post is uploaded - the modal closes and then the page refreshes**
* Splash page formatting with invalid login issue
* Photo upload is crossing over to the top at 100%

### 6/19/2019
* Fixed show page refresh issue by deconstructing `{post}` in the action creator
  * Cannot read property of defined when I create posts now. This has to be due to the `{post}`
* A new issue where refreshing a show page works, but trying to change the post URL to another post does not work on the initial load, but does after refreshing.
* **Need to Refactor Modal Logic Directly into Components to preserve state when editing/deleting posts**
* Cannot figure out how to close modals upon submission of an event or a redirect - Some sort of event listener or mapping of the closemodal dispatch to props
* Push show page fix and delete
* Need to render or errors or submission of photo complete message

### 6/21/2019
* Consider how my state is handling the action of posts leading to potential undefined and requiring that post deconstruction
* Avoiding Nesting of Comments in Posts, but having the comments pull to a post, based on the post_id
* **Users can only delete post/comments if they are the author_id/user_id **
  * Right now anyone can delete any post

### 6/23/2019
* **Comments are working on the backend, just need to render components**

### 6/24/2019
* Comments are up and running
* Delete rampant redundant code
* Likes are working on the back end
  * Index logic in the backend to prevent like from being added when a user likes the same thing again
  * Need to create logic on front end along with heart render logic
  * **Need to do a fetchAllcomments for the counter in a separate component**
* **Splash page formatting fix upon logging in and rendering user errors**
* Running into an error with state? or object? when creating new post - every child needs a div issue

### 6/25/2019
* Able to add or delete comments
* Able to add or like posts only
* Modal closes upon successful photo render/upload

### 6/26/2019
* Added event listener to comment via reactRef
* **Need to add delete comment/post functionality only if you made the comment or post**

### 7/2/2019
* Likes and comments are being rendered on show page
* Comments can only be deleted if you are the user who made it.
  * On the backend as well
* fetchCommentsbyPost done
* fetchLikesbyPost?

### 7/3/2019
* Styling changes on Post Show for caption and comment texts

### Pending Adds
* <del>Like Counter - Should the fetchlikesAll by Post be embedded into this?</del>
* User profile
  * Individual components of photos - that will re-render when added - via an index
  * Upload a profile photo
  * Show followers
* Follow people
* Boxes on the side 
  * User Box: User picture, username, user alias
  * Stories 
  * Suggestions for you Box 

### 7/5/2019
* Like Counter added

### 7/9/2019
* User profile is rendering with 90% of the formatting complete
  * Relevant links to need to be placed on photos and usernames

### 7/10/2019
* Follow and Unfollow - Front end and backend complete
* <del>An auth or protected route is needed for logging out of the show page of the User and a post</del>
* Loading animation for photo(don't exit modal instructions)
* Liking comments
* <del>Relevant links</del>
* Major N+1 Query with users when loading Index page
* username in url instead of users/:userId
* Upload User Photo functionality for profile dashboard
* fullname on signup not hitting the backend
* need link for user on show page caption

### 7/18/2019

* Full Stack Project: The upload photo page looks like it could use some styling to mirror Instagram more closely. I don't think we should be able to see beneath the modal. (due July 23, 2019)
* Full Stack Project: Is it possible to reverse the order of images on your user's show page? Currently, a new posted photo goes to the bottom of the list. (due July 23, 2019)
* Uploading the photo on the User page does not render the newly uploaded photo.
