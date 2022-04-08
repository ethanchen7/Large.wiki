# Sidebar
A sidebar is going to be displayed in all pages of our app, EXCEPT the splash page.
* GET /
* GET /my-stories
* GET /my-stories/new
* GET /user/:id(\\d+)
 
# **Route /**
This page displays a splash page, if not logged in. If logged then your feed displays.

Route to page
GET /

Routes from page
POST /login  


# **Route /new-story**
This page displays a container that lets the logged-in user type their story with a title.

Route to page
GET /new-story

Route from page
POST /new-story

# **Route /^@[\w-]{3,15}**
This page is displaying a user profile.

Route to page
GET /^@[\w-]{3,15}

Route from page
GET /^@[\w-]{3,15}/:storyId(\\d+)
POST /^@[\w-]{3,15}/:storyId(\\d+) --making a comment







