# FrontEnd Routes
* `/login`
* `/signup`
* `/` -homepage
* `/profile/:userId` -user profile with backed projects
* `/profile/:userId/comments` -all of the user's comments
* `/profile/:userId/about` -user profile and a short bio
* `/profile/profile/projects` -current users projects
* `/discover` -projects index (redirects to `/discover/advanced`)
* `/discover/advanced/:categoryId` -search by category
* `/:categoryName` -index page for projects with that category
* `/start` -create new project
* `/projects/:userId/:projectId/edit` -edit project
* `/projects/:projectId/:projectName` -project main page
* `/projects/:projectId/:projectName/comments` -display backer comments index for project
* `/projects/:projectId/:projectName/updates` -displays list of updates associated with project
* `/projects/:projectId/:projectName/posts/:updateId` -displays full update for project
* `/projects/:projectId/:projectName/faqs` -displays frequently asked question for project
* `/projects/:projectId/:projectName/description` -displays main description for project
* `/projects/:projectId/:projectName/rewards` -displays project's rewards

# Back End Routes

## users
** GET /api/users - returns the user information for the User Search feature**
** POST /api/users - sign up**

## projects
** `GET /api/projects` returns relevant projects (filtered by data/params)**
** `GET /api/projects/:id` returns a project**
** `POST /api/projects` creates a new project**
** `PATCH /api/projects` updates a new project**
** `DELETE /api/projects` deletes a new project**