## Frontend Routes

+ `Root`
  + `App`
    + `HeaderNavBar` - Search bar, Username, Logout button, Homepage button goes here
    + `SideNavBar`
    + (main component)
    + `Footer`

  For all, `HeaderNavBar`, `SideNavBar` and `Footer` will remain rendered

+ `/`
  + `Splash` - Homepage
+ `/login`
  + `SessionForm` - Form to login
+ `/signup `
  + `SessionForm` - Form to sign up
+ `/videos`
  + `VideoIndex` - All videos
    + `VideoIndexItem`
+ `/users/:userId`
  + `ProfileIndex` - Profile page for a user
  + `VideoIndex` - also renders that user's videos
      + `VideoIndexItem`
+ `/videos/new`
  + `VideoForm` - form to create a new video
+ `/videos/:videoId`
  + `VideoShow` - Goes to video's page
  + `CommentIndex` - Shows all comments for that video
    + `CommentIndexItem`
+ `/videos/:videoId/edit`
  + `VideoForm` - form to edit existing video
