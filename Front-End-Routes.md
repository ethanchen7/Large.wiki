# Sidebar
A sidebar is going to be displayed on all pages of our app, EXCEPT the splash page.
* **`GET /`**
* **`GET /my-stories`**
* **`GET /my-stories/new`**
* **`GET /user/:id(\\d+)`**
 
# **Route /**
This page displays a splash page, if not logged in. If logged then your feed displays.

Route to page
- **`GET /`**

Routes from splash page
- **`POST /login`**
- **`POST /signup`**

Routes from HOME page
- **`POST /logout`**


# **Route /my-stories**
This page displays a container that lets the logged-in user

Route to page
- **`GET /my-stories`**

Route from page
- **`GET /my-stories/:id(\\d+)`**
- **`PUT /my-stories/:id(\\d+)/edit`**
- **`DELETE /my-stories/:id(\\d+)`**

# **Route /my-stories/new**
This page is displaying the page where the user types in their story.

Route to page
- **`GET /my-stories/new`**

Route from page
- **`POST /my-stories/new`**

# **Route /user/:id**
See the user profile.

Route to page
- **`GET /user/:id`**

Route from page IF OWN PROFILE
- **`GET /my-stories/:id(\\d+)`**
- **`PUT /my-stories/:id(\\d+)/edit`**
- **`DELETE /my-stories/:id(\\d+)`**

Route from page
- **`GET /my-stories/:id(\\d+)`**
- **`GET /user/:id`** --for a different user
- **`GET /user/:id/followers`**







