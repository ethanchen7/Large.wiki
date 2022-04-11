API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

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
