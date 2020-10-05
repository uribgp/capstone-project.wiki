

### Users

- Sign Up
    - Post /api/users
- User page
    - Get /api/users/:user_id

### Session

- Sign in
    - Post /api/session
- Sign out
    - Delete /api/session

### Projects

- Show Project 
    - Get /api/projects/:project_id
- Create New Project
    - Post /api/projects 
- Delete Project
    - Delete /api/projects/:project_id
- Update Project
    - Patch /api/projects/:project_id 

### Categories

- Show Category Page
    - Get /api/categories 
- Show All Projects of Category
    - Get /api/:category_id/projects 

### Backings
- Show Backings of Project
    - Get /api/projects/:project_id/backings 
- Back a Project
    - Post /api/projects/:project_id/backings 

### Rewards

- Fetch all rewards for a project
    - Get /api/projects/:project_id/rewards 
- Create a new reward for your project
    - Post /api/projects/:project_id/rewards 

