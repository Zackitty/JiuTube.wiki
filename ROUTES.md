# Routes

## API Routes

| Route                    | Method | Description                           |
| ------------------------ | ------ | ------------------------------------- |
| /users                   | POST   | User sign up action                   |
|                          | GET    | Get all users.                        |
| /users/:id               | GET    | User page                             |
|                          | PATCH  | Editing user details                  |
|                          | DELETE | Deleting your account                 |
| /users/signin            | POST   | Sign in                               |
| /forums                  | GET    | List all threads                      |
|                          | POST   | Create a new thread                   |
| /forums/:id              | GET    | Show thread                           |
|                          | POST   | Create Post in thread                 |
|                          | DELETE | Delete thread.                        |
| /forums/:id/post/:id     | GET    | Load Specific Post                    |
|                          | PATCH  | Edit specific post in thread          |
|                          | DELETE | Delete a post                         |
| /comments                | GET    | Get all the comments in chat          |
|                          | POST   | Post comment in the chat              |
| /comments/:id            | GET    | Get specific comment in chat          |
|                          | POST   | Create an update for a petition       |
|                          | DELETE | Delete a comment in the cha           |

## Front End Routes

| Route                         | Description                                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------- |
| /                             | Home page, Video Player and Chat Box.                                                                   |
| /forums                       | Forum of threads for discussion                                                                         |
| /u/me                         | Current User's Page With Avatar and any information they'd like to share                                |
| /u/:userid/edit               | User profile edit page                                                                                  |
| /thread/:id                   | A thread in the forum for discussion                                                                    |
| /thread/:id/post/:id          | The card for a specific post in the thread                                                              |
