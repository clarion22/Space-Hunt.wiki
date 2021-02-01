## Login

As an **unauthorized user**, I want to **be able to login to the website via
a form**, so that I can **access my private information**.

### Login Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message `Invalid Login :( please try again.`
- What happens if the user enters the wrong password?
  - Display the message `Invalid Login :( please try again.`
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  - We will use token-based auth for now

### Login Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/login` route
   - **Then** there will be a login form with an email and password field and a
     "Login" button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I will be redirected to the `/login` route

## Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access Goodbuild**.

### Signup Questions

- Will the user enter a username and an email address to signup?
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

### Signup Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/signup` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters
   and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `Password must be at least 6 characters long.`
4. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in

## Demo User

As a **first-time user who just wants to demo GoodBuilds**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access GoodBuilds without having to go through
the trouble of creating a new account**.

### Demo User Questions

- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/login` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message `Invalid Login :( please try again.`
- What happens if the user enters the wrong password?
  - Display the message `Invalid Login :( please try again.`
- Should this story include allowing a user to reset their password?
  - Not yet -- maybe in a future story
- Should logging in use session-based or use token-based authentication?
  - We will use token-based auth for now

### Demo User Acceptance Criteria

**Given** that I'm a logged-out user and

- **When** I'm on the `/login` route
- **Then** there will be a login form with an email and password field and a
  "Login" button to submit the form.

2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message
     `Invalid Login :( please try again.`
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I will be redirected to the `/login` route

## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

### Logout Questions

- Will the user see a status that confirms a succesful logout?
  - The user will be shown a div with a logout successful message.
- Where should the user be redirected after logging out?
  - The user will be redirected to the login page.
- If the user closes the browser then will the session persist?
  - The session will be managed by our token authentication timeout but not by the browser
- What route will the logout use?
  - The '/logout' route

### Logout Acceptance Criteria

1. **Given** that I am a logged-in user
   - **When** I click the logout button
   - **Then** the server will activate the '/logout' route and I will be redirected to the login page as an unauthorized user
2. **Given** that I am logged-out user
   - **When** I successfuly logged out
   - **Then** I will no longer have privileges granted to authorized users

## Projects

As a **logged-in user**, I want to **see all the furniture types as a grid on the homepage**, so that I can **navigate more easily to the project I am interested in**.

### Projects Questions

- Who will be able to search projects?
  - Everyone regardless of authentication.
- What route will be use for Projects?
  - The route would be /home to get to the project page.
- How will the projects look on the page?
  - The projects will be displayed in a column grid with an image and a title/subheading/comment count.

### Projects Acceptance Criteria

1. **Given** that I am a user on the site

   - **When** I want to find a project
   - **Then** I will use the home page to navigate to the project I am interested in

2. **Given** that I am a user on the site

   - **When** I want to find a project
   - **Then** I will use the project search feature

3. **Given** that I am a user on the site
   - **When** a projects page is opened
   - **Then** it will display the project title, the images of the project, the description, and all user commetns and replies.

## Discussion

As a **logged-in user**, I want to **leave comments on a project page**, so that I can **share my opinion with the audience**.

### Discussion Questions

- How will the user leave comments on the project?
  - The user will be able to leave comments to their workshop by typing their comment in the review field.
- Can a user delete comments?
  - Yes they can remove comments by clicking the delete button.

### Discussion Acceptance Criteria

1. **Given** that I am a logged-in user on the site

   - **When** I want to leave a comment on the project page
   - **Then** I type my comment in the discussion input field and click the submit button.

## Reviews

As a **logged-in user**, I want to **leave a reply on a comment**, so that I can **share my opinion on the comment.**.

As a **unauthenticated user**, I want to **view the comments and replies**, so that I can **read other people's opinions**.

### Review Questions

- Can any user leave a reply?
  - Only logged-in users are able to leave a reply.
- What happens if an unauthenticated user tries to leave a review?
  - The comment box is not available until a user is logged in.
- Can any user see a review?
  - Yes, all users have access to this functionality
- How does a logged-in user leave a review?
  - There will be a text input for the user to type in and a submit button.
- Can the user make more than one reply per comment?
  -Yes the user is not limited to just one comment.
- How will a user know that the comment has been submitted?
  - An AJAX call will be made and a reply will be displayed under the comment.

### Review Acceptance Criteria

1. **Given** that I am an unauthenticated user on the site

   - **When** I want to leave a reply on a comment
   - **Then** I must sign up or log in

2. **Given** that I am a logged-in user on the site

   - **When** I want to leave a reply on a comment
   - **Then** I can fill in the text input on the project page and click submit when the reply has been written

3. **Given** that I am a logged-in user on the site
   - **When** I have typed a reply on a comment and clicked submit
   - **Then** the reply will appear in the comment thread

