Frontend Routes

* /login
* /signup
* /root - project feed, homepage, list of projects and categories
* /projects/new - create a project
* /projects/:projectId - project show view
* /projects/:projectId/edit - update a project

Backend Routes

* POST /api/users - sign up

* GET /api/projects - returns projects (filtered by category and randomization)
* GET /api/projects/:id - returns a project
* POST /api/projects - creates a project
* PATCH /api/projects/:id - edit a project
* DELETE /api/projects/:id - remove a project

* GET /api/rewards - All Rewards
* POST /api/rewards - Create A reward
