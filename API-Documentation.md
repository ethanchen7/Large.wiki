API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Claps
* A logged in user can submit a clap on any story, besides their own.
- **`POST /stories/:id/clap/new`**

## Comments
* A logged in user can submit a comment on any story.
- **`POST /comment/new`**
