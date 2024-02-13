This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Projects

### Get all projects
Returns a list of all the projects
- Request
  - Method: GET 
  - URL: /api/projects
  - Body: None


### **!!!BONUS GOAL!!!** Add Query Filters to Get All Projects
Return projects filtered by query parameters
- Request
  - Method: GET 
  - URL: /api/projects
  - Body: None
  - Query Params
    - page: integer, minimum: 1, maximum: 10, default: 1
    - size: integer, minimum: 1, maximum: 20, default: 10
    - title: string, optional
    - location: string, optional
    - endDate: string, optional

### Get the details of one project
Returns the details of one project
- Request
  - Method: GET
  - URL: /api/projects/<int:projectId>
  - Body: None


### Create a new project
Creates and returns a new project
- Requires: AUTHENTICATION
- Request
  - Method: POST
  - URL: /api/projects
  - Body: True

### Edit an existing project
Edits and returns an existing project
- Requires: AUTHORIZATION
- Request
  - Method: PUT
  - URL: /api/projects/<int:projectId>



### Delete a project
Deletes an existing project
- Requires: AUTHORIZATION
- Request
  - Method: DELETE
  - URL: /api/projects/<int:projectId>


## Categories
**KICKSTARTER doesn't have this**

### Get all of the categories
Returns a list of all of the categories
- Request
  - Method: GET
  - URL: /api/categories 


### Get all projects belonging to specified category
Returns a list of all of the projects belonging to the category
- Request
  - Method: GET
  - URL: /api/categories/<str:categoryName>


## Rewards
### Get all of a project's rewards
Returns a list of the project's rewards
- Request
  - Method: GET
  - URL: /api/<int:projectId>/rewards


### POST /api/projects/<int:projectId>/rewards/new
**AUTHORIZATION REQUIRED**
Create a new reward for a project

### PUT /api/projects/<int:projectId>/rewards/edit
**AUTHORIZATION REQUIRED**
Edit an existing reward

### DELETE /api/projects/<int:projectId/rewards>
**AUTHORIZATION REQUIRED**
Delete a reward

## Backing Projects
### GET /api/projects/<int:projectId>/backers
Returns a list of the project's backers

**GET CONFIRMATION**
### GET /api/projects/<int:projectId>/rewards/<int:rewardId>/backers
Returns a list of the project's reward level's backers

### POST /api/projects/<int:projectId>/rewards/<int:rewardId>
**AUTHENTICATION REQUIRED**
User backs the project at rewardId level

**BONUS GOAL**
### PUT /api/projects/<int:projectId>/rewards/<int:rewardId>/edit
**AUTHENTICATION REQUIRED**
User edits backing the project at rewardId level

**BONUS GOAL**
### DELETE /api/projects/<int:projectId/rewards>
**AUTHENTICATION REQUIRED**
Delete a reward

**BONUS GOAL**
## Likes

### GET /api/users/<int:userId>/likes
**AUTHORIZATION REQUIRED**
Returns a list of the user's likes

### POST /api/projects/<int:projectId>/like
**AUTHENTICATION REQUIRED**
Like a project

### DELETE /api/projects/<int:projectId>/like
**AUTHORIZATION REQUIRED**
Unlike a project