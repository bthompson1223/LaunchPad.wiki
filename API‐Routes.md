This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

##Projects
### GET /api/projects

### GET /api/projects/<int:projectId>

### POST /api/projects/new

### PUT /api/projects/<int:projectId>/edit

### DELETE /api/projects/<int:projectId>


##Categories
### GET /api/categories **KICKSTARTER doesn't have this**
### GET /api/categories/<str:categoryName>

##Rewards









A logged in user may delete one of their own FauxComments, removing it from the list of visible FauxComments without causing a refresh/redirect.

DELETE /api/fauxcomments/:id
FauxLikes
A logged in user can FauxLike or FauxUnlike a FauxTweet or FauxComment with visible confirmation without causing a refresh/redirect.

POST /api/fauxtweets/:id/likes
POST /api/fauxcomments/:id/likes
DELETE /api/fauxtweets/:id/likes
DELETE /api/fauxcomments/:id/likes