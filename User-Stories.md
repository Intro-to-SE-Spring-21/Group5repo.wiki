# User Story #1   Register Account  
As a user, I want to be able to create my account and login information  
[Additional Feature]  
Priority: High  
Risk: Low  
Story Points: 2  

Sub Stories:  
* As a user, I want to be able to click the Register button and set up my account

Task Breakdown:
* Make Register Page
* Enter username, password, and confirm password
* Store info into database

Acceptance Testing:
* Click register
* Enter valid username and password and confirm password
* Verify user data stored into database

***

# User Story #2   Login to Account  
As a user, I want to be able to create my account and my login information.  
[Additional Feature]  
Priority: High  
Risk: Low  
Story Points: 2  

Sub Stories:  
* As a user, I want to be able to submit my login information to log into my account
* As a user, I want to be sent directly to the home page after successfully logging in

Task Breakdown:
* Make Login Page
* Enter username and password
* Verify login information
* Redirect to home page

Acceptance Testing:
* After registering, login is required
* Enter login username and password
* Check database for stored username and password
* Login and return user to home page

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
* Make Post a Beanz Page
* Enter Tweet title and body
* Store information in database
* Redirect to home page

Acceptance Testing:
* Requires user to be logged in
* Click post on home page
* Enter in title/body
* Store each tweet into database
* Display tweet and other tweets on feed

***

# User Story #4   Like a Tweet  
As a user, I want to be able to like a tweet  
[Core Feature]  
Priority: High  
Risk: Low  
Story Points: 2  

Sub Stories:  
* As a user, I want to be able to click a button that will symbolize a like

Task Breakdown:
* Create Like button
* Add 1 like to number of likes
* Show updated like count

Acceptance Testing:
* Click on a tweet from feed/home page
* View and press the like button
* Like count should increase by 1 and display updated count
* Continue on home page with tweet

***

# User Story #5   Follow a User  
As a user, I want to be able follow a user from my user account  
[Core Feature]  
Priority: High  
Risk: Low  
Story Points: 2  

Sub Stories:  
* As a user, I want to be able to click a button to follow a user

Task Breakdown:
* Create Follow User button
* Add Follower to followed user and Following to following user
* Store follow information for both users

Acceptance Testing:
* Click On the Follow Button from home page
* Increment followed user's Follower count by 1
* Increment following user's Following count by 1
* Updates both user's Follow list and continues on home page

***

# User Story #6   View User Profile  
As a user, I want to be able to view a user's profile and feed  
[Additional Feature]  
Priority: Low  
Risk: Medium  
Story Points: 3  
Sub Stories:  
* As a user, I want to be able to click on a user's account and view their profile
* As a user, I want to be able to click on a user's account and view posts from them and users they follow

Task Breakdown:
* Create User Profile page
* Include user info, feed, and tweet contents
* Access database information to display information

Acceptance Testing:
* Once the user clicks on a View Profile button from home page, redirect the User Profile page
* Displays username, handle, bio, and follow info
* Feed should consist of their tweets and tweets from users they follow

***

# User Story #7   View General Feed  
As a user, I want to be able to view a feed of general posts
[Additional Feature]  
Priority: Medium  
Risk: Medium  
Story Points: 2  
Sub Stories:  
* As a user, I want to be able to scroll through posts from all users

Task Breakdown
* Create General Feed on home page
* Access database to display tweets, tweet info, and user info

Acceptance Testing:
* Once someone enters the website, the user should be directed to the home page
* The left column should contain the General Feed of all tweets

***

# User Story #8   View User's Follower/Following List  
As a user, I want to be able to view a list of the user's followers  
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
* Access database to display follow information


Acceptance Testing:
* Upon clicking Follow User, following info for both users is stored and updated
* Click on either user's followers or following
* Redirect to Follow Page and displays a list of followers and following users

***

# User Story #9   Settings Page  
As a user, I want to be able to change my bio and username  
[Additional Feature]  
Priority: Low  
Risk: Low  
Story Points: 2  
Sub Stories:  
* As a user, I want to be able to go to a page to change my username
* As a user, I want to be able to go to a page to change my bio

Task Breakdown:
* Create Settings Page
* Store entered data in database to replace pre-existing data

Acceptance Testing:
* Once the user clicks on the settings button while logged in, redirects to the settings page
* User can either change username or bio
* Saves new data and stores it into the database

***