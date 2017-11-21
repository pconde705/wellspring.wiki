# Component Hierarchy

## Main Page
* Route: /#/
* Navbar
* Backer Stats
* Projects View
  * Project Categories
  * Project Examples

## Navbar
* Sign in
* Search
* Start a Project
* Explore (all projects)

## Sign in
* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login
* Components: session

## Show Page
* Route: /#/projects/projectId
* State: project, backers, money, 
* Components:
  * ProjectContainer
  * RewardItem

## Create New Page
* Route /#/projects/new
* State: project, money
* Components: projectForm

## Edit Page
* Route /#/projects/projectId/edit
* State: project, money
* Components: projectForm