This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Projects

### Get all projects
Returns a list of all the projects
- Request
  - Method: GET 
  - URL: /api/projects
  - Body: None

**BONUS GOAL**
### Add Query Filters to Get All Projects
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


### POST /api/projects/new
**AUTHENTICATION REQUIRED**
Create a new project

### PUT /api/projects/<int:projectId>/edit
**AUTHORIZATION REQUIRED**
Edit an existing project

### DELETE /api/projects/<int:projectId>
**AUTHORIZATION REQUIRED**
Delete a project

## Categories
**KICKSTARTER doesn't have this**
### GET /api/categories 
Returns a list of all of the categories

### GET /api/categories/<str:categoryName>
Returns a list of all of the projects belonging to the category

## Rewards
### GET /api/<int:projectId>/rewards
Returns a list of the project's rewards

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