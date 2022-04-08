API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Stories
* A logged in user may delete their own stories from /my-stories without refreshing. If we are deleting from /user/:id, page refreshes upon successful deletion.
- **DELETE /my-stories/:id**

* A logged in user may update their own posts.
- **PUT /my-stories/:id**

