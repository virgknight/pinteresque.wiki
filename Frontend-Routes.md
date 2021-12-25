## Organization for Frontend Components:
* Root
  * App
    * `NavBar`
      * `Logo`
    * [Main Components]

## If not logged in:
* `/`
  * `SplashContent`
    * `LogInHeader`
    * `SignUpHeader`
    * `ExternalLinks` to include GitHub, LinkedIn, etc. links
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

Note: Pinterest offers next to no functionality to non-logged in users, so very little is needed.

## If logged in:
* `/`
  * `LoggedInNav`
    * `SearchBar`
    * `NotificationBell`
    * `Inbox`
    * `Profile`
    * `Settings`
  * `CreatePinButton` 
  * `HelpCenterButton`
* `/` (exact match only)
  * `PinsIndex`
    * `PinsIndexItem`
* `/:userid/_saved`
  * `ProfileHeader`
    * `FollowerList`
    * `FollowingList`
    * `EditProfileButton` for logged in user only
  * `BoardsIndex`
    * `BoardsIndexItem`
  * `CreateBoardButton`
* `/:userid/:boardid`
  * `BoardDisplay`
  * `EditBoardForm` for board belonging to logged in user only
* `/boards/new`
  * `BoardForm`
* `pins/:pinid`
  * `PinDisplay`
  * `EditPinForm` for pin belonging to logged in user only
* `pins/new`
  * `PinForm`

## Modals
* Sign up
* Login
* New Board