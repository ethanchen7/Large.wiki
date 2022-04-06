### Stories

## Read

- As a logged in user, display stories related to my favorited tags.
- As a not-logged in user, display any recent stories.

Acceptance Criteria:
- The Story Feed should display stories relevant to the user.
- The list of stories should be easy to read and tell apart from one another. (spacing, font, formatting)
- Each story should include a link to that story's single resource page (/user/:storyname)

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

- As a logged in user, I can delete my archives, drafts, and published stories, so that I can remove unwanted articles.

Acceptance Criteria

- There should be a drop down menu under each draft/archive/published story with an option that allows me to delete.
- Perform a check to ensure that the user is deleting their own story.
- After clicking delete, perform a check to confirm if they would like to delete or cancel.
- Upon successful deletion, notify the user with a fixed banner that times out after 5 seconds.