## ***Sign Up***
As an unregistered User, I want to create an account using a sign-up form. 
### **Acceptance Criteria**
### When I am on /signup page:
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] The user is redirected to an appropriate page (determined by the developer).
- [ ] The user has some indication that the user is now logged in. 

### When I submit invalid data on the /signup form:
- [ ] If the username/email already exists, the signup form fails
- [ ] A message is displayed to the end user indicating which fields are invalid. 
 


## ***Login Functionality***
As a User, I want to login with my previously created account so I can use the website via /login form. 
### **Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with a correct username and password and clicking a Login button the user is logged in.  
- [ ] The user is redirected to an appropriate page (determined by the developer).
- [ ] The user can visually identify they have been logged in by having their user picture displayed in the navigation bar. 

### When I submit invalid data on the /signup form:
- [ ] If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] A message is displayed to the end user indicating which fields are invalid. 


## ***Logout Functionality Complete***
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
### **Acceptance Criteria**
- [ ] A link/button appears in the user display menu for Log Out (only when logged in).
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 



## ***Demo Login Functionality Complete***
As an unregistered user, I can use a Demo Account so that I can use the application without having to use the signup form.  
### **Acceptance Criteria**
- [ ] A link/button appears in the /login Form titled “Demo Login”  (only when logged out).
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.


## ***Post Functionality Complete***
As a registered User, I want to create a Post, including a picture and caption. 
### **Acceptance Criteria**
### Create a Post
- [ ] A button is available to create a post
- [ ] A form will be displayed to add the URL of the picture and the caption. 

### Read a Post
- [ ] The new post will appear in the user profile, and also in the feed of the users who follow me. 

### Edit a Post
- [ ] A button is available to edit my post.
- [ ] A form will be display to edit the caption.

### Delete a Post
- [ ] A button is available to delete my post.

## ***Comment Functionality Complete***
As a registered User, I want to create a comment on any picture posted. 
### **Acceptance Criteria**
### Create a Comment
- [ ] A text area is available to comment on any picture.

### Read Comments
- [ ] My new comment will appear on the top of the picture’s comment section.

### Edit a Comment
- [ ] A button is available to edit comments that I have made.
- [ ] An input box will be displayed to edit the comment I want to change.

### Delete a Comment
- [ ] A button is available to delete my comment.

## ***Likes Functionality Complete***
As a registered User, I want to give a like on any picture posted. 
### **Acceptance Criteria**
### Create a Like
- [ ] An on/off like button is available to give a like to any picture posted in the small and large version of it.

### View Likes
- [ ] A counter for all likes of a given post will appear on the bottom of the picture, after the caption.

### Unlike
- [ ] A button is available to unlike any pictured I have already liked.


## ***Photo Feed Functionality Complete***
As a registered User, I want to be able to see all the pictures posted by those I follow.
### **Acceptance Criteria**
- [ ] As a logged in user, I will be able to see the posts of those I follow on my home feed, ordered by date.

## ***Follow Functionality Complete***
As a registered User, I want to follow another user profile and see their posts. 
### **Acceptance Criteria**
### Create a Follow
- [ ] An on/off follow button is available to any user on the platform.
- [ ] Followed users posts will be displayed on my main page (Photo Feed).
### Delete a Follow
- [ ] A button is available to unfollow any followed user.
