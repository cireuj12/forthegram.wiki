### 5/30/2019
* In application.js file order of `//= require jquery` and `//= require jquery_ujs` matters needs to be above `//= require_tree.`
* `gem 'jquery-rails'` needs to be accessible throughout not just in development or test
* AuthRoutes not working in User Authentication - still able to go to login and signup pages even after being loggedin.