## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
   when logged out
  + `Splash`
     + `SessionForm`
   when logged in 
     + analogous to /feed
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `PhotoIndex`
    + `PhotoIndexItem`
+ `/users/:userId`
  + `ProfileComponent`
  + `UserPhotoIndex`
    + `UserPhotoIndexItem`
+ `/photos/new`
  + `PhotoSubmissionForm`
+ `/photos/:photoId`
  + `PhotoShow`
     + `AddCommentForm`
+ `/photos/:photoId/edit`
  + `PhotoForm`
## Still not done will finalize by today - EJ 5/27/2019
/*-----BONUS-------*/
+ `/stories/new`
  + `StoriesubmissionForm`
+ `/stories/:photoId`
  + `Storieshow`
+ `/stories/:photoId/edit`
  + `Story`