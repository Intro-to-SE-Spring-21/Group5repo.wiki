# User Story #1   Register  
As a user, I want to be able to create my account and login information.  
[Additional Feature]  
Priority: High  
Risk: Low  
Story Points: 2  

Sub Stories:  
* As a user, I want to be able to click the Register button and set up my account

Task Breakdown:
* Make Register Page
* Create/Enter username/handle
* Create/Enter password/confirm password
* Redirect to home page

Acceptance Testing:
* Once a user decides to create an account, clicks register.
* User enters valid username and password and confirms password.
* Stores user data into database.

***

# User Story #2   Login  
As a user, I want to be able to create my account and my login information.  
[Additional Feature]  
Priority: High  
Risk: Low  
Story Points: 2
  
Sub Stories:  
* As a user, I want to be able to submit my login information to log into my account
* As a user, I want to be sent directly to my feed after successfully logging in

Task Breakdown:
* Make Login Page
* Enter username
* Enter password
* Redirect to home page

Acceptance Testing:
* After registering, login is required.
* User enters login username and password.
* Check database for stored username and password.
* Login and return user to feed/home page.

***

# User Story #3   Post a Tweet  
As a user, I want to be able to post a tweet and have others view the post.  
[Core Feature]  
Priority: High  
Risk: Low  
Story Points: 2  
Sub Stories:  
* As a user, I want to be able to click a button that allows me to post a tweet
* As a user, I want to be able to type in a message and post it
* As a user, I want my post to be visible by those who follow me

Task Breakdown:
* Make Tweet Page
* Enter Tweet Title
* Enter tweet details
* Redirect to home page

Acceptance Testing:
* Requires user to be logged in.
* Click post on home/feed page.
* Enter in title/content.
* Stores each tweet into database.
* Displays your tweet/ other tweets on feed.

***

# User Story #4   Like a Tweet  
As a user, I want to be able to like a tweet  
[Core Feature]  
Priority: High  
Risk: Low  
Story Points: 2  
Sub Stories:  
* As a user, I want to be able to click a button that will symbolize a like
* As a user, I want to be able to click the like button to unlike a tweet if it is already liked

Task Breakdown:
* Have Like Button
* Add 1 like to number of likes

Acceptance Testing:
* Click on a tweet from feed/home page.
* View and press the like button and should change like number by 1 and store like number.
* Continue on home page with tweet.

***

# User Story #5   Follow a User  
As a user, I want to be able follow a user from my user account.  
[Core Feature]  
Priority: High  
Risk: Low  
Story Points: 2  
Sub Stories:  
* As a user, I want to be able to click a button to follow a user

Task Breakdown:
* Click Follow User Button
* Add Follower to user
* Store information/ID about user
* Change Button To Unfollow Button

Acceptance Testing:
* Click On the Follow Button from Home/Feed Page
* Changes User following by 1 and for other user followed by 1.
* Updates Follower/Following and continues on Feed Page.

***

# User Story #6   View User Profile  
As a user, I want to be able to view a user's profile/tweets.  
[Additional Feature]  
Priority: High  
Risk: Medium  
Story Points: 3  
Sub Stories:  
* As a user, I want to be able to click on a user's account and view their posts  
* As a user, I want to be able to click on a user's account and view their profile

Task Breakdown:
* Create User Profile Page
* Redirect to Profile Page via Search
* Redirect to Profile Page via user tweet

Acceptance Testing:
* Once the user clicks on a user handle from homepage, redirect the user profile page.
* Displays follower/following info and also username and BIO.
***

# User Story #7   View Personal Feed  
As a user, I want to be able to view my feed of other user’s posts  
[Additional Feature]  
Priority: High  
Risk: Medium  
Story Points: 3  
Sub Stories:  
* As a user, I want to be able to scroll through posts from users I follow.

Task Breakdown:
* Open Home Page
* View tweets of who user is following

Acceptance Testing:
* Once a user is logged in to their account. Display a new feed.
* The feed should consist of who they are following's tweets.

***

# User Story #8   View General Feed  
As a user, I want to be able to view a feed of general posts when not logged in  
[Additional Feature]  
Priority: Medium  
Risk: Medium  
Story Points: 2  
Sub Stories:  
* As a user, I want to be able to scroll through posts from random users while not logged in

Task Breakdown
* Open Home Page
* View randomized tweets

Acceptance Testing:
* Once someone enters the website, the user should be directed to the login page.
* Click on the button and path to the feed with the randomized tweets.

***

# User Story #9   View User's Follower/Following List  
As a user, I want to be able to view a list of a user's connections  
As a user, I want to be able to view a list of who the user is following  
[Additional Feature]  
Priority: Medium  
Risk: Low  
Story Points: 2  
Sub Stories:  
* As a user, I want to be able to scroll through a list of who the user is following  
* As a user, I want to be able to scroll through a list of the user's followers

Task Breakdown:
* Create Follower/Following Page
* Display who a user is following and followers of user


Acceptance Testing:
* Once the user ends up following/followed, info is stored and updated.
* Click on either users followers or following.
* Redirect to the page and displays a list of users followers/ following.

***

# User Story #10   Settings Page  
As a user, I want to be able to change login info  
[Additional Feature]  
Priority: Low  
Risk: Low  
Story Points: 2  
Sub Stories:  
* As a user, I want to be able to go to a page to change my user name
* As a user, I want to be able to go to a page to change my password
* As a user, I want to be able to go to a page to change my profile picture
* As a user, I want to be able to go to a page to change my bio

Task Breakdown:
* Create Settings Page
* Click change username or password
* Enter new username or password

Acceptance Testing:
* Once the user clicks on the settings button while logged in, redirects to the settings page.
* User can either change username, password, or edit BIO.
* Saves new data and stores it into the database.

***

# Optional User Story   Notifications  
As a user, I want to be able to receive notifications  
[Optional Feature]  
Priority: Low  
Risk: High  
Story Points: 3  
Sub Stories:  
* As a user, I want to be notified when someone likes my post  
* As a user, I want to be notified when someone follows me  

***

# Optional User Story   Private Account  
As a user, I want to be able to make my account private  
[Optional Feature]  
Priority: Low  
Risk: High  
Story Points: 2  
Sub Stories:  
* As a user, I want to be able to hide my account from the public  
* As a user, I want to be able to make my tweets invisible unless someone follows me  

***

# Optional User Story   Comments  
As a user, I want to be able to comment under a post  
[Optional Feature]  
Priority: Low  
Risk: High  
Story Points: 2
Sub Stories:  
* As a user, I want to be able to post a comment in reply to another post  