# FrontEnd Routes
* `/login`
* `/signup`
* `/` -homepage
* `/profile/:userId` -user profile with backed projects
* `/profile/:userId/comments` -all of the user's comments
* `/profile/:userId/about` -user profile and a short bio
* `/profile/projects` -current users projects
* `/discover` -projects index (redirects to `/discover/advanced`)
* `/discover/:categoryId` -search by category
* `/:categoryName` -index page for projects with that category
* `/startProject` -create new project
* `/projects/:projectId/edit` -edit project
* `/projects/:projectId/` -project main page
* `/projects/:projectId/comments` -display backer comments index for project
* `/projects/:projectId/updates` -displays list of updates associated with project
* `/projects/:projectId/updates/:updateId` -displays full update for project
* `/projects/:projectId/faqs` -displays frequently asked question for project
* `/projects/:projectId/description` -displays main description for project
* `/projects/:projectId/rewards` -displays project's rewards

# Back End Routes

## users
* GET /api/users - returns the user information for the User Search feature
* POST /api/users - sign up

## categories
* `GET /api/categories - returns all categories`
* `GET /api/categories/:id returns a category`

## projects
* `GET /api/projects` returns relevant projects (filtered by data/params)
* `GET /api/projects/:id` returns a project
* `POST /api/projects` creates a new project
* `PATCH /api/projects/:id` updates a project
* `DELETE /api/projects/:id` deletes a project

## rewards
* `GET /api/projects/:id/rewards` returns relevant projects 
* `GET /api/projects/:id/rewards/:id` returns a project reward
* `POST /api/projects/:id/rewards` creates a new project reward
* `PATCH /api/projects/:id/rewards/:id` updates a single project reward 
* `DELETE /api/projects/:id/rewards/:id` deletes a single project reward

## updates
* `GET /api/projects/:id/updates` returns a project's updates
* `GET /api/projects/:id/updates/:id` returns a single project update
* `POST /api/projects/:id/updates` creates a new project update
* `PATCH /api/projects/:id/updates/:id` updates a single project update
* `DELETE /api/projects/:id/updates/:id` deletes a single project update