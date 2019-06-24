### 5/30/2019
* In application.js file order of `//= require jquery` and `//= require jquery_ujs` matters needs to be above `//= require_tree.`
* `gem 'jquery-rails'` needs to be accessible throughout not just in development or test
* AuthRoutes not working in User Authentication - still able to go to login and signup pages even after being loggedin.
  * Due to issue in session and users reducer(that pushed into the state), the AuthRoute is not able to hit the session. This was checked by using getstate(logged was not used in middleware- I should add this too). The store did not have the proper data while the backend did.
  * `{entities: {…}, session: {…}, errors: {…}}
entities:
users:
undefined: {username: "hello1", email: "hello1"}
__proto__: Object
__proto__: Object
errors: {session: Array(0)}
session:
id: undefined
__proto__: Object
__proto__: Object`
  * The issue was not in the reducers, but it was in the _users  partial for the json jbuilder. I was not extracting :id and it was missing in `json.extract! user, :id, :username, :email`
  * Fixed the issue where the splash sign up page was still loading in the login page

### 6/5/2019
* Warning: Each child in a list should have a unique "key" prop.
  * Moved the key={post.id} which is a reference that react needs into the actual div in `<div className="index-container" key={post.id}>` instead of in ` <PostIndexItem post={post}/> </div> `
* Not mapping OwnProps to the PostIndexItem which was preventing both the Modal and the show page button(the post Id was not being passed to open the showpage)


### 6/24/2019
* PostsReducer cannot read property id of undefined, because of {post} upon createPost
* The promise comment that is returned from the CreateCommentAjax call is returned as undefined
* action.post.post and action.comment.comment was due to the jbuilde return of doing a do.