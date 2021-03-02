# User Auth

## Sign Up
### As an unauthorized user, I want to be able to create an account, so that I can use the application's services.
### Questions

* Will the user enter a username and an email to signup?
    * The user will enter both a username and an email to signup.
* Will we confirm their password during signup?
    * The user will be required to confirm their password during signup.
* What routes should we use for signup?
    * There will be no dedicated route for signup; we will use a modal that is accessible through the navbar.
* Where should the user be redirected after signup?
    * The user will be redirected to whatever page they came from.
* What happens if the user with the username or email already exists?
    * The user will be shown an error in the form notifying them that the username and/or email they have provided has already been used by another account.
* What happens if the user enters the wrong password confirmation?
    * The user will be notified that their password fields do not match.

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
    * **When** I click on the `Sign Up` button in the NavBar
    * **Then** there will be a form that pops up with an email, username, and two password fields with a "Sign Up" button to submit the form
2. **Given** that I'm a user trying to make an account,
    * **When** I try to fill out the form with an email or username that already exists with valid password fields and press Enter or press the "Sign Up" button
    * **Then** I will see an error message notifying me that `A User with that username already exists` and/or `A User with that email already exists`
3. **Given** that I'm a user trying to make an account,
    * **When** I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button,
    * **Then** I will see an error message notifying me that my `Password must be at least 6 characters long.`
4. **Given** that I'm a user trying to make an account,
    * **When** I try to fill out the form with a valid email, username, and password fields and press Enter or press the "Sign Up" button,
    * **Then** I will be redirected to the last page I was on, now authenticated.
5. **Given** that I'm a user that just signed up
    * **When** I refresh the any page in the site
    * **Then** I will still be logged in.

## Login
### As an unauthorized user, I want to be able to login to the website via a form, so that I can create, read, updated, and delete content from my account.
### Questions

* How will the user login?
    * The user will enter a username or email and their password to login.
* What fields will be required to login?
    * The user will be required to input at least one of either their email or username and their password.
* What routes should we use for login?
    * There will be no dedicated route for login; we will use a modal that is accessible through the navbar.
* Where should a user be redirected after logging in?
    * The user will be redirected to whatever page they came from.
* What happens if the authentication fails?
    * The user will be shown an error in the form notifying them that their provided credentials did not match.

### Acceptance Criteria

1. **Given** that I'm a logged-out user and
    * **When** I click on the Login button in the NavBar
    * **Then** there will be a form with a "Username or Email" field, a password field, and a "Login" button to submit the form.
2. **Given** that I'm a logged-out user and
    * **When** I try to fill out the form with an invalid email/username and password combination and press Enter or press the "Login" button
    * **Then** I will see an error message notifying me that `The provided credentials do not match. Please try again.`
3. **Given** that I'm a logged-out user and
    * **When** I try to fill out the form with a valid username/email and password combination and press Enter or press the "Login" button
    * **Then** I will be redirected to whatever page I came from.
4. **Given** that I'm a logged in user
    * **When** I refresh my browser on any page
    * **Then** I will still be logged in
5. **Given** that I am a logged-out user
    * **When** I try to navigate to any creation forms (post creation or comment creation)
    * **Then** I will be redirected to the home page and be shown the "Login" modal.

## Logout
### As an authorized user, I want to be able to logout of the website, so that I can hide my account information and privileges from the rest of the users on this device.
### Questions

* How will the user logout?
    * The user will logout through a button in the navbar.
* Where should the user be redirected after logging out?
    * The user will be redirected to the home page.

### Acceptance Criteria

1. **Given** that I'm a logged-in user and
    * **When** I'm on any route
    * **Then** I should be able to access the Logout button in the NavBar and log out of my account.
2. **Given** that I'm a logged-in user and
    * **When** I click the `Log out` button
    * **Then** I will be redirected back to the `/` page.

## Demo User
### As an unauthorized user, I want to be able to demo the functionality of Qwerkey with a Demo User account, so that I can access and use Qwerkey without having to create an account or log in with a preexisting account,
### Questions

* Where can a user login as a Demo User?
    * A user can login as a Demo User in both the Login and Sign Up modals.
* What functionality should the Demo User be able to accomplish?
    * A Demo User will be able to view all content including the forms, but will not be able to submit new content (posts, comments, and ratings).
    * There will be seed data that represents what it would look like if the Demo User could make posts, comments, and ratings.
* What functionality should be restricted for real users only?
    * Only real users will be able to make posts, comments, and retailer ratings.

### Acceptance Criteria

# Posts

## Create
### As an authorized user, I want to be able to be able to create new posts, so that I can share my ideas with everyone else.
### Questions

* How will users create new posts?
    * Logged in users will have access to a form accessible through the navbar.
* What fields will be required?
    * The form will require a `title` and either a `body` or one or more `images`.
* What other fields will be available?
    * While the form will only require either a body or one or more images, a user can opt to have both.
* Where should the user be redirected upon a successful form submission and post creation?
    * The user will be redirected to the new post's page at `/q/:communityName/:postId`.
* What will happen if the form submission doesn't meet the requirements?
    * The form will render errors notifying the user of the missing field(s).

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I am on any page,
    * **Then** I will be able to click a button `Create a Post` in the navbar which will show a form for creating a new post.
2. **Given** that I am an authenticated user,
    * **When** I submit the form with a title and a body or images,
    * **Then** I will be redirected to the new post's page at `/q/:communityName/:postId`.
3. **Given** that I am an authenticated user,
    * **When** I submit a form with missing fields,
    * **Then** I will see errors that notify me of which fields are missing.

## Read
### As an user, I want to be able to be able to read all posts, so that I can find new ideas.
### Questions

* What routes will show all the posts?
    * Posts will be viewable on the home page and on the community page that the post belongs to.

### Acceptance Criteria

1. **Given** that I am a user,
    * **When** I am on the home page or a community's page,
    * **Then** I will see the corresponding posts.

## Update
### As an authorized user, I want to be able to be able to update my posts, so that I can share my updated ideas with everyone else.
### Questions

* How will users update their posts?
    * Users will have access to an Edit button on their posts' pages that renders a form in a modal.
* What fields will be required?
    * The form will require that the title field and either a body or one or more images be filled.
* What other fields should be available?
    * While the form will only require either a body or one or more images, a user can opt to have both.
* Where should the user be redirected upon a successful form submission and form update?
    * The user will stay on the current page, the edit modal will close, and the post will have updated to match the changes specified in the form.
* What will happen if the form submission doesn't meet the requirements?
    * The form will render errors notifying the user of the missing field(s), the modal will not close, and the page will not change to match the current changes.

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I am on a post's page that I created,
    * **Then** I will see an Edit button.
2. **Given** that I am an authenticated user,
    * **When** I click on an Edit button for one of my posts,
    * **Then** I will see a form similar to the Create Post form with the fields filled out to match the previous state of my post.
3. **Given** that I am an authenticated user,
    * **When** I submit the form with valid fields,
    * **Then** I will be shown my updated post.
4. **Given** that I am an authenticated user,
    * **When** I submit the form without valid fields,
    * **Then** I will be shown errors in the form notifying me of the invalid inputs in my form.

## Delete
### As an authorized user, I want to be able to be able to delete my posts, so that I can reflect my current ideas with everyone else.
### Questions

* How will users be able to delete their posts?
    * Users will have access to a Delete button on their posts' pages that renders a confirmation modal.
* What will happen to the post after deletion?
    * The post will still display, but with `[Deleted]` where the content would be.
* What will happen to the comments on that post after deletion?
    * The comments will still stay, and only the post will have been updated.
    * This way the comments that people have found noteworthy to be saved won't be removed and can still be referenced.

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I am on a post's page that I created,
    * **Then** I will see a Delete button.
2. **Given** that I am an authenticated user,
    * **When** I click on a Delete button for one of my posts,
    * **Then** I will see a confirmation modal pop up requesting that I either confirm my delete of the post or cancel the deletion.
3. **Given** that I am an authenticated user,
    * **When** I confirm 'Yes' on the delete confirmation modal,
    * **Then** I will be redirected to the community page that the post was associated with.
4. **Given** that I am an authenticated user,
    * **When** I confirm 'No' on the delete confirmation modal,
    * **Then** I will see the modal close and I will remain on my post's page.

# Comments

## Create
### As an authorized user, I want to be able to be able to create new comments, so that I can share my ideas within the context of a post or another comment with everyone else.
### Questions

* How will users create new comments?
    * Users will have access to a form on the post's page where users can comment.
* What fields will be required?
    * Only the body field will be required.
* What other fields will be available?
    * There will be no other fields available.
* Where should the user be redirected upon a successful form submission and comment creation?
    * The user will stay on the page and see their comment appear as a new comment on the post.
* What will happen if the form submission doesn't meet the requirements?
    * The form will render errors notifying the user that their comment submission doesn't meet the requirements.

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I am on a post's page,
    * **Then** I will see a form right below the post's content that will allow me to create a comment attached to the post.
2. **Given** that I am an authenticated user,
    * **When** I am on a post's page with preexisting comments,
    * **Then** I can click `Reply` on a comment to create a comment that is a child of the preexisting comment.

## Read
### As an authorized user, I want to be able to be able to read all comments, so that I can find new ideas.
### Questions

* How will comments show up?
    * Comments will show up on the post's page that they correspond to.

### Acceptance Criteria

1. **Given** that I am a user,
    * **When** I am on a post's page,
    * **Then** I will see the first 7 comment threads associated with the post.

## Update
### As an authorized user, I want to be able to be able to update my comments, so that I can share my updated ideas with everyone else.
### Questions

* How will users update their comments?
    * Users will have access to an Edit button on comments that they've written that opens a modal with an Edit Comment form.
* What fields will be required?
    * Only the body field will be required.
* What other fields will be available?
    * There will be no other fields available.
* Where should the user be redirected upon a successful form submission and comment update?
    * The user will stay on the page and see their comment appear as a new comment on the post.
* What will happen if the form submission doesn't meet the requirements?
    * The form will render errors notifying the user that their comment submission doesn't meet the requirements.

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I am on a post's page with my comments,
    * **Then** I will see an Edit button on my comments.
2. **Given** that I am an authenticated user,
    * **When** I click on the Edit comment button,
    * **Then** I will see an Edit Comment form that is prepopulated with the correct information.
3. **Given** that I am an authenticated user,
    * **When** I submit the Edit Comment form with valid fields,
    * **Then** I will see the updated comment on the page.
4. **Given** that I am an authenticated user,
    * **When** I submit the form without the proper fields filled
    * **Then** I will see errors notifying me that my submission doesn't meet the requirements.

## Delete
### As an authorized user, I want to be able to be able to delete my comments, so that I can reflect my current ideas with everyone else.
### Questions

* How will users be able to delete their comments?
    * Users will have access to a Delete button on comments that they're written that opens a modal with a Delete Comment Confirmation.
* What will happen to the comment after deletion?
    * The comment will display `[Deleted]` where the original content was.
* What will happen to the comments on that comment after deletion?
    * Comments that are descendants of the deleted comment will still exist.

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I am on a post's page with my comments
    * **Then** I will see a Delete button on my comments.
2. **Given** that I am an authenticated user,
    * **When** I click the Delete button for one of my comments,
    * **Then** I will see a confirmation modal pop up requesting that I either confirm my delete of the comment or cancel the deletion.
3. **Given** that I am an authenticated user,
    * **When** I confirm 'Yes' on the delete confirmation modal,
    * **Then** I will see that my comment's body has been changed to `[Deleted]`.
4. **Given** that I am an authenticated user,
    * **When** I confirm 'No' on the delete confirmation modal,
    * **Then** I will see the modal close and I will remain on the current post's page.

# Retailer Ratings

## Create
### As an authorized user, I want to be able to be able to create new ratings about retailers, so that I can share my ideas with everyone else.
### Questions

* How will users create new ratings?
    * Users can create ratings about retailers on the retailer's page.
* What fields will be required?
    * Only a rating will be required.
* What other fields will be available?
    * No other fields will be available.
* Where should the user be redirected upon a successful form submission and rating creation?
    * The user will stay on the retailer's page and see that their rating has been created.
* What will happen if the form submission doesn't meet the requirements?
    * The form will render the errors notifying the user that their submission doesn't meet the requirements.

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I am on a retailer's page
    * **Then** I will see a Rate this Retailer button
2. **Given** that I am an authenticated user,
    * **When** I click on the Rate this Retailer button
    * **Then** I will see a Modal pop up allowing me to create a new rating.
3. **Given** that I am an authenticated user,
    * **When** I submit the form with a valid rating,
    * **Then** I will see my rating on the retailer's page.
4. **Given** that I am an authenticated user,
    * **When** I submit the form without a valid rating,
    * **Then** I will see errors notifying me that my submission did not meet the requirements.

## Read
### As an authorized user, I want to be able to be able to read all ratings about retailers, so that I can find new ideas.
### Questions

* What page will show the ratings for a retailer?
    * The retailer's page will show all the ratings of that retailer.
    * The retailers page will show all the retailers and their average rating.

### Acceptance Criteria

1. **Given** that I am a user,
    * **When** I am on a retailer's page
    * **Then** I will see the ratings for the retailer.
2. **Given** that I am a user,
    * **When** I am on the retailers page
    * **Then** I will see the retailers with their average rating.

## Update
### As an authorized user, I want to be able to be able to update my ratings about retailers, so that I can share my updated ideas with everyone else.
### Questions

* How will users update their ratings?
    * Users will be able to update
* What fields will be required?
    * Only a rating will be required.
* What other fields will be available?
    * No other fields will be available.
* Where should the user be redirected upon a successful form submission and rating update?
    * The user will stay on the retailer's page and see that their rating has been updated.
* What will happen if the form submission doesn't meet the requirements?
    * The form will render the errors notifying the user that their submission doesn't meet the requirements.

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I am on a retailer's page that has my ratings
    * **Then** I will see an Edit button by my ratings.
2. **Given** that I am an authenticated user,
    * **When** I click on the Edit button
    * **Then** I will see a Modal pop up allowing me to update my rating.
3. **Given** that I am an authenticated user,
    * **When** I submit the Edit Rating form with a valid rating
    * **Then** I will see my updated rating on the retailer's page.
4. **Given** that I am an authenticated user,
    * **When** I submit the Edit Rating form with an invalid rating
    * **Then** I will see errors notifying me that my submission doesn't meet the requirements.

## Delete
### As an authorized user, I want to be able to be able to delete my ratings about retailers, so that I can reflect my current ideas with everyone else.
### Questions

* How will users be able to delete their ratings?
    * Users can delete their rating with a Delete button on their rating.
* What will happen to the rating after deletion?
    * The row for the rating will be deleted from the table and will not count towards the retailer's ratings.

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I am on a retailer's page that has my ratings
    * **Then** I will see a Delete button by my rating.
2. **Given** that I am an authenticated user,
    * **When** I click on the Delete button
    * **Then** I will see a Delete Confirmation modal with options to delete the rating or not.
3. **Given** that I am an authenticated user,
    * **When** I confirm 'Yes' on the delete confirmation modal,
    * **Then** I will see that my rating has been deleted.
4. **Given** that I am an authenticated user,
    * **When** I confirm 'No' on the delete confirmation modal,
    * **Then** I will see the modal close and I will remain the current retailer's page.

# Search
### As an unauthorized user, I want to be able to search for content that may or may not exist on that app, so that I can try to find what I'm looking for.
### Questions

* How will users be able to search?
    * Users can search through a search field in the navbar.
* What fields will the search term be looking through?
    * The search will look through Post titles and bodies, Comment bodies, and Retailer names and descriptions.
* How can users narrow their search?
    * Users can choose an option in a dropdown that will filter the results by only looking through a specific field marked by the dropdown.
* Will there be a separate search results page?
    * Yes, after submitting a search, the results will render on a different page.

### Acceptance Criteria

1. **Given** that I am an authenticated user,
    * **When** I search for a keyword without any filter,
    * **Then** I will see a search results page that shows all posts, comments, and retailers that include my keyword somewhere.
2. **Given** that I am an authenticated user,
    * **When** I search for a keyword with a filter,
    * **Then** I will see a search results page that shows all the results with my keyword matching what I selected in the dropdown to narrow the results.

---

# Bonus

# Communities

## Create
### As an authorized user, I want to be able to be able to create new communities, so that I can share my ideas with everyone else.
### Questions

* How will users create new communities?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and community creation?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Read
### As an authorized user, I want to be able to be able to read all communities, so that I can find new ideas.
### Questions

* What route will show all communities?

### Acceptance Criteria

## Update
### As an authorized user, I want to be able to be able to update my communities, so that I can share my updated ideas with everyone else.
### Questions

* How will users update new communities?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and community update?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Delete
### As an authorized user, I want to be able to be able to delete my communities, so that I can reflect my current ideas with everyone else.
### Questions

* How will users be able to delete their communities?
* What will happen to that community?
* What will happen to all posts in that community?

### Acceptance Criteria

# Tags

## Create
### As an authorized user, I want to be able to be able to create new tags, so that I can share my ideas with everyone else.
### Questions

* How will users create new tags?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and tag creation?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Read
### As an authorized user, I want to be able to be able to read all tags, so that I can find new ideas.
### Questions

* What routes will show all tags?

### Acceptance Criteria

## Update
### As an authorized user, I want to be able to be able to update my tags, so that I can share my updated ideas with everyone else.
### Questions

* How will users update new tags?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and tag update?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Delete
### As an authorized user, I want to be able to be able to delete my tags, so that I can reflect my current ideas with everyone else.
### Questions

* How will users be able to delete their tags?
* What will happen to that tag?
* What will happen to all posts that have that tag?

### Acceptance Criteria

# Post Ratings

## Create
### As an authorized user, I want to be able to be able to create new ratings on posts, so that I can share my ideas with everyone else.
### Questions

* How will users create new post ratings?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and post rating creation?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Read
### As an authorized user, I want to be able to be able to read all ratings on posts, so that I can find new ideas.
### Questions

* What route will show post ratings?

### Acceptance Criteria

## Update
### As an authorized user, I want to be able to be able to update my ratings on posts, so that I can share my updated ideas with everyone else.
### Questions

* How will users update their post ratings?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and post rating update?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Delete
### As an authorized user, I want to be able to be able to delete my ratings on posts, so that I can reflect my current ideas with everyone else.
### Questions

* How will users delete their post ratings?
* What will happen to that post rating?

### Acceptance Criteria

# Comment Ratings

## Create
### As an authorized user, I want to be able to be able to create new ratings on comments, so that I can share my ideas with everyone else.
### Questions

* How will users create new comment ratings?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and comment rating creation?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Read
### As an authorized user, I want to be able to be able to read all ratings on comments, so that I can find new ideas.
### Questions

* What route will show all comment ratings?

### Acceptance Criteria

## Update
### As an authorized user, I want to be able to be able to update my ratings on comments, so that I can share my updated ideas with everyone else.
### Questions

* How will users update their comment ratings?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and comment rating update?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Delete
### As an authorized user, I want to be able to be able to delete my ratings on comments, so that I can reflect my current ideas with everyone else.
### Questions

* How will users be able to delete their comment ratings?
* What will happen to that comment rating?

### Acceptance Criteria

# Meetups

## Create
### As an authorized user, I want to be able to be able to create new meetups, so that I can share my ideas with everyone else.
### Questions

* How will users create new meetups?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and meetup creation?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Read
### As an authorized user, I want to be able to be able to read all meetups, so that I can find new ideas.
### Questions

* What route will show meetups?

### Acceptance Criteria

## Update
### As an authorized user, I want to be able to be able to update my meetups, so that I can share my updated ideas with everyone else.
### Questions

* How will users update their meetups?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and meetup update?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Delete
### As an authorized user, I want to be able to be able to delete my meetups, so that I can reflect my current ideas with everyone else.
### Questions

* How will users delete their meetups?
* What will happen to that meetup?

### Acceptance Criteria

# Messages

## Create
### As an authorized user, I want to be able to be able to create new messages, so that I can share my ideas with someone else.
### Questions

* How will users create new messages?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and message creation?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Read
### As an authorized user, I want to be able to be able to read all messages that I have sent or that have been sent to me, so that I can be updated.
### Questions

* What routes will show messages?

### Acceptance Criteria

## Update
### As an authorized user, I want to be able to be able to update my messages, so that I can share my updated ideas with someone else.
### Questions

* How will users update their messages?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and message update?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Delete
### As an authorized user, I want to be able to be able to delete my messages, so that I can reflect my current ideas with someone else.
### Questions

* How will users delete their messages?
* What will happen to that message?

### Acceptance Criteria

# Retailers

## Create
### As an authorized user, I want to be able to be able to create new retailers, so that I can share my keyboards with everyone else.
### Questions

* How will users create new retailers?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and retailer creation?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Read
### As an authorized user, I want to be able to be able to read all retailers, so that I can find new places to shop.
### Questions

* What routes will show retailers?

### Acceptance Criteria

## Update
### As an authorized user, I want to be able to be able to update my retailers, so that I can share my updated wares with everyone else.
### Questions

* How will users update their retailers?
* What fields will be required?
* What other fields will be available?
* Where should the user be redirected upon a successful form submission and retailer update?
* What will happen if the form submission doesn't meet the requirements?

### Acceptance Criteria

## Delete
### As an authorized user, I want to be able to be able to delete my retailers, so that I can reflect my current state of affairs.
### Questions

* How will users delete their retailers?
* What will happen to that retailer?
* What will happen to the retailer ratings associated to that retailer?

### Acceptance Criteria

