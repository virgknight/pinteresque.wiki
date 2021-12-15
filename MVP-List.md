Pinter-esque is a clone of Pinterest, an image-sharing application in which users can discover, organize, and save "ideas" in the form of images, gifs, and small videos.

### 1. Hosting on Heroku (0.5 days)

### 2. Splash/Authentication (2 days)
* Landing page will prompt a user to sign in or sign up before using Pinteresque
* User can create a new account, log into an existing account, or use a demo login to access the whole site
* When signing up, users will be asked to provide information to populate their profile (email, username, interests) that can be edited at a later time
* If an invalid input is provided at any point in the sign up or log in process, appropriate error messages will be displayed. These will be cleared on navigating away from the form's page.
* A user will not be able to access any site functionality unless logged in

### 3. Profile (3 days)
* Each user will have a personalized profile page which displays: 
    * Saved pins
    * Boards
    * Follower/following lists
    * Edit profile button
    * New pin/board button
    * Sort By toggle

### 4. Boards/Pins (3 days)
* Boards are collections of pins that can be either public or private
* Pins are individual images/gifs/videos with short text descriptions that are associated with a user and/or a board
* Users can create, save, edit, and delete boards and pins

### 5. Follows (2 days)
* Users can follow or unfollow other users or other users' individual boards
* Users will receive notifications when a followed user creates or saves a pin, or if a pin is created/saved to a followed board
* Users can visit followed users' profiles from the Following list

### 6. Discover Feed on homepage (3 days)
* Discover feed will display a collection of images from followed users/boards and "recommended" images based on follow activity
* Users can click an image from the feed to view its info
* Users can save an image via a save button presented on hover and while viewing its info after clicking it

### 7. Production README (0.5 days)

## Bonuses
### Notifications
* Users are notified when a followed user or board saves a new pin
* Users are notified when another user follows them or one of their boards
* Users are notified when another user pins an image that the user created

### Private boards
* Boards can be toggled to be private or public (default)
* Private boards can only be viewed by the user that created them
* When a user follows another user, they are not notified of new pins to private boards