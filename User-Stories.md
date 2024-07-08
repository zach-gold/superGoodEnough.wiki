# MVP User Stories

## Route Management (CRUD)

### Create Route
1. **Create Route**
   - As a logged in user, I want to be able to add a new climbing route.
   - When I'm on the `/new-route` page:
     - I can fill out and submit a form with details like name, grade, location, and description.
   - So that I can share new routes with the climbing community.

### View Routes
2. **View Routes**
   - As a logged in or logged out user, I want to be able to view a list of climbing routes.
   - When I'm on the `/routes` page:
     - I can see a searchable and filterable list of all routes.
   - So that I can find routes to climb.
   - As a logged in or logged out user, I want to view detailed information about a specific climbing route.
   - When I'm on the `/routes/:id` page:
     - I can see the route's name, grade, location, description, and other details.
   - So that I can learn more about the route.

### Update Route
3. **Update Route**
   - As a logged in user, I want to be able to edit the details of a climbing route I have added.
   - When I'm on the `/routes`, `/routes/:id`, or `/users/:id/routes` pages:
     - I can click "Edit" to make changes to the route information.
   - So that I can correct or update the information.

### Delete Route
4. **Delete Route**
   - As a logged in user, I want to be able to delete a climbing route I have added.
   - When I'm on the `/routes`, `/routes/:id`, or `/users/:id/routes` pages:
     - I can click "Delete" to permanently remove the route.
   - So that I can remove incorrect or obsolete information.

## Ascent Logging (CRUD)

### Create Ascent Log
5. **Create Ascent Log**
   - As a logged in user, I want to log my ascents with details like date, style, and notes.
   - When I'm on the `/new-ascent` page:
     - I can fill out and submit a form to log my climb.
   - So that I can track my climbing progress.

### View Ascent Logs
6. **View Ascent Logs**
   - As a logged in user, I want to view a list of my logged ascents.
   - When I'm on the `/ascents` or `/users/:id/ascents` pages:
     - I can see a list of all my logged ascents.
   - So that I can review my climbing history.
   - As a logged in or logged out user, I want to view logged ascents on a specific route's page.
   - When I'm on the `/routes/:id` page:
     - I can see a list of ascents logged for that route.
   - So that I can see who has climbed it and how they did.

### Update Ascent Log
7. **Update Ascent Log**
   - As a logged in user, I want to be able to edit the details of an ascent log.
   - When I'm on the `/ascents`, `/ascents/:id`, or `/users/:id/ascents` pages:
     - I can click "Edit" to make changes to the ascent information.
   - So that I can correct or update my climbing records.

### Delete Ascent Log
8. **Delete Ascent Log**
   - As a logged in user, I want to delete an ascent log.
   - When I'm on the `/ascents`, `/ascents/:id`, or `/users/:id/ascents` pages:
     - I can click "Delete" to permanently remove the ascent log.
   - So that I can remove incorrect or unwanted records.

# Future Features User Stories

## User Profiles (Partial CRUD)

### View User Profile
9. **View User Profile**
   - As a logged in or logged out user, I want to view user profiles with personal information and climbing stats.
   - When I'm on the `/users/:id` page:
     - I can see the user's profile information and climbing stats.
   - So that I can learn more about other climbers.

### Update User Profile
10. **Update User Profile**
    - As a logged in user, I want to edit my profile information.
    - When I'm on the `/profile/edit` page:
      - I can update my personal information and climbing stats.
    - So that I can keep my profile up to date.

### Delete User Profile
11. **Delete User Profile**
    - As a logged in user, I want to delete my profile.
    - When I'm on the `/profile` page:
      - I can click "Delete" to permanently remove my account and all associated data.
    - So that I can remove my account if I no longer wish to use the site.

## Climbing Areas (CRUD)

### Create Climbing Area
12. **Create Climbing Area**
    - As a logged in user, I want to add a new climbing area with a hierarchical structure (e.g., Country > Region > Crag > Sector).
    - When I'm on the `/new-area` page:
      - I can fill out and submit a form with details about the climbing area.
    - So that I can share new climbing areas with the community.

### View Climbing Areas
13. **View Climbing Areas**
    - As a logged in or logged out user, I want to view a list of climbing areas in a hierarchical structure.
    - When I'm on the `/areas` page:
      - I can see a list of all climbing areas, organized hierarchically.
    - So that I can find areas to climb.
    - As a logged in or logged out user, I want to view detailed information about a specific climbing area.
    - When I'm on the `/areas/:id` page:
      - I can see the area's name, location, and other details.
    - So that I can learn more about the climbing area.

### Update Climbing Area
14. **Update Climbing Area**
    - As a logged in user, I want to edit the details of a climbing area I have added.
    - When I'm on the `/areas`, `/areas/:id`, or `/users/:id/areas` pages:
      - I can click "Edit" to make changes to the area's information.
    - So that I can correct or update the information.

### Delete Climbing Area
15. **Delete Climbing Area**
    - As a logged in user, I want to delete a climbing area I have added.
    - When I'm on the `/areas`, `/areas/:id`, or `/users/:id/areas` pages:
      - I can click "Delete" to permanently remove the climbing area.
    - So that I can remove incorrect or obsolete information.

## Social Features

### Follow User
16. **Follow User**
    - As a logged in user, I want to follow other climbers.
    - When I'm on the `/users/:id` or `/profile` pages:
      - I can click "Follow" to start following another climber.
    - So that I can stay updated on their activities and progress.

### Comment on Route
17. **Comment on Route**
    - As a logged in user, I want to comment on climbing routes.
    - When I'm on the `/routes/:id` page:
      - I can write and submit comments about the route.
    - So that I can share my experiences and tips with others.

### Comment on Ascent
18. **Comment on Ascent**
    - As a logged in user, I want to comment on logged ascents.
    - When I'm on the `/ascents/:id` or `/routes/:id` pages:
      - I can write and submit comments about the ascent.
    - So that I can engage with other climbers about their achievements.

### Activity Feed
19. **Activity Feed**
    - As a logged in user, I want to see an activity feed showing recent activities from users I follow.
    - When I'm on the `/feed` page:
      - I can see a list of recent activities from the climbers I follow.
    - So that I can stay updated on their climbing activities.
