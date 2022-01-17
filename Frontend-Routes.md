# Frontend Routes
## /
When no one is logged in, this page displays a splash page with a button for logging in and a button for signing up.
When a registered user is logged in, this page displays the user's buddy list by default.
* GET /
## /signup
This page displays a sign up form.
* GET /signup
* POST /signup
## /login
This page displays a log in form.
* GET /login
* POST /login
## /buddies
This page redirects to the buddies view of the home page.
* GET /buddies
* POST /buddies
## /buddies/new
This page displays a form for adding a buddy.
* GET /buddies/new
## /buddies/:id
This page displays the details for a specific buddy.
* GET /buddies/:id
* POST /buddies/:id
## /buddies/:id/edit
This page displays a form for editing a buddy's information.
* GET /buddies/:id/edit
## /buddies/:id/delete
This page displays a confirmation page for deleting a buddy.
* GET /buddies/:id/delete
* POST /buddies/:id/delete
## /groups
This page redirects to the groups view of the home page.
* GET /groups
* POST /groups
## /groups/new
This page displays a form for adding a group.
* GET /groups/new
## /groups/:id
This page displays the details for a specific group.
* GET /groups/:id
* POST /groups/:id
## /groups/:id/edit
This page displays a form for editing a group's information.
* GET /groups/:id/edit
## /groups/:id/delete
This page displays a confirmation page for deleting a group.
* GET /groups/:id/delete
* POST /groups/:id/delete