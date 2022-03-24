# "/"

- For logged in users this page displays a user's task feed, and redirects users who are not logged in to "/login" page
    - GET /

## "/login"

- This page displays the login form
    - GET /login
    - POST /login

## "/sign-up"

- This page displays sign up form with email, username, password, name
    - GET /signup
    - POST /signup

## "/lists/:listId"

- This displays the a specific list page with its related tasks
    - GET /lists/:listId