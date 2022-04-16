# Stories

## Read

- As a logged in user, I can display stories by tags
- When not logged in, I can not view any stories. Only the splash page.

Acceptance Criteria:
- The main Story Feed should list new stories.
- The Story Feed should have a toggle to display stories relevant to the user (determined by relevant tags).
- The list of stories should be easy to read and tell apart from one another. (spacing, font, formatting)
- Each story should include a link to that story's single resource page (/stories/:storyId)

## Create

- As a logged in user, I can create a new story, so that I can contribute to the site and share my thoughts.

Acceptance Criteria:

- There should be a button ("write") in the nav side-bar to (https://medium.com/new-story)
- Story should contain title, body.
- Stories can be saved as drafts if not published.
- Upon submission, should redirect to the published story.

## Update

- As a logged in user, I can edit my own stories, so that I can make changes to my posts as desired.
- As a logged in user, I can archive my own stories, so that I can un-publicize my posts but save them in my archives.
- As a logged in user, I can edit my own drafts, so that I can make changes to my drafts.

Acceptance Criteria:

- There should be a drop down menu under each draft/archive/published story with an option that allows me to edit. 
- There should be a drop down menu under each draft/archive/published story with an option that allows me to archive. 
- When the edit button is pressed, it should take us to the publishing/edit page with prepopulated story data.
- Validators are max length of _ , image should be a max size of _, title should be a max length of _.

## Delete

- As a logged in user, I can delete my published stories, so that I can remove unwanted articles.

Acceptance Criteria

- There should be a drop down menu under each draft/archive/published story with an option that allows me to delete.
- Perform a check to ensure that the user is deleting their own story.
- After clicking delete, perform a check to confirm if they would like to delete or cancel.
- Upon successful deletion, notify the user with a fixed banner that times out after 5 seconds.

# Claps

## Read

- As a logged in user (not when not-logged in), I want to be able to see the number of claps on each story.

Acceptance Criteria
- There should be a clap icon on each story, with a number indicating the total claps to the right of the icon.

## Create

- As a logged-in user, I want to be able to clap stories that I like, so that I can show my support and enthusiasm for this story.

Acceptance Criteria
- Clap icon darkens when hovered
- The clap count updates live with DOM manipulation
- Clicking the clap icon sends a fetch to POST /clap

# Comments

## Read

- As a logged in user, I want to be able to read comments on any story.

Acceptance Criteria
- When I click on the comment icon, a side window should appear with the comments, so that I can scroll and read.
- Comments should display the author of the comment, and the time it was posted.
- I should be able to toggle the window to close it.

## Create

- As a logged in user, I want to be able to create comments on any story.

Acceptance Criteria
- At the top of the side window, there should be a textbox with a placeholder that says "What are your thoughts?". This textbox should allow me to post my comment.
- When I submit my comment, it should show up at the top of the comments.

# Tags

## Read

- As a logged in user, I should be able to see the tag that each story is assigned.

Acceptance Criteria
- Before you click the story, the tag should be shown in the story container under the preview.


## Create

- As a logged in user, I should be able to create tags to assign the stories that I create.

Acceptance Criteria
- When I am publishing a story, there should be an option to assign the story to a tag of which I type.
- When successfully published, the story can be previewed with the tag. 

# Follows

## Read 

- As any user, I can see how many followers someone has. 

Acceptance Criteria
- When I click on any story, I should be able to see the user, along with the number of followers they have.

## Create

- As a logged in user, I can follow other users.
- Other logged in users can follow me.

Acceptance Criteria
- There should be a follow button on the content bar that allows me to follow that user.

## Delete

- As a logged in user, I can unfollow a user.

Acceptance Criteria
- Users that I already follow should show an unfollow button. 
- When I click "unfollow", the button should toggle back to "Follow".
- The user should be removed from my following list.