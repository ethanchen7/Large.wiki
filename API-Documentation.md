API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* API route to create a user.
- **`POST /users`**

* API route to log in a user.
- **`POST /token`**

## Stories
* A logged in user can read their own stories.
- **`GET /my-stories`**

* A logged in user can create their own stories. 
- **`POST /my-stories/new`**

* A logged in user may delete their own stories from /my-stories without refreshing. If we are deleting from /user/:id, page refreshes upon successful deletion.
- **`DELETE /my-stories/:id`**

* A logged in user may update their own posts.
- **`PUT /my-stories/:id`**

## Claps
* A logged in user can submit a clap on any story, besides their own.
- **`POST /story/:id/clap/new`**

## Comments
* A logged in user can submit a comment on any story.
- **`POST /story/:id/comment/new`**

* A logged in user can edit their own comment on any story, without refreshing the page.
- **`PUT /comment/id`**

* A logged in user can delete their own comment on any story, without refreshing the page.
- **`DELETE /comment/id`**
