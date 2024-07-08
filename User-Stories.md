# MVP User Stories

## Route Management (CRUD)

### Create Route

   - As a logged in user, I want to be able to add a new climbing route.
   - When I'm on the `/new-route` page:
     - I can fill out and submit a form with details like name, grade, location, and description.
   - So that I can share new routes with the climbing community.

### View Routes

   - As a logged in or logged out user, I want to be able to view a list of climbing routes.
   - When I'm on the `/routes` page:
     - I can see a list of all routes.
   - So that I can find routes to climb.
   - As a logged in or logged out user, I want to view detailed information about a specific climbing route.
   - When I'm on the `/routes/:id` page:
     - I can see the route's name, grade, location, description, and other details.
   - So that I can learn more about the route.

### Update Route

   - As a logged in user, I want to be able to edit the details of a climbing route I have added.
   - When I'm on the `/manage-routes` page:
     - I can click "Edit" to make changes to the route information.
   - So that I can correct or update the information.

### Delete Route

   - As a logged in user, I want to be able to delete a climbing route I have added.
   - When I'm on the `/manage-routes` pages:
     - I can click "Delete" to permanently remove the route.
   - So that I can remove incorrect or obsolete information.

## Ascent Logging (CRUD)

### Create Ascent Log

   - As a logged in user, I want to log my ascents with details like date, style, and notes.
   - When I'm on the `/new-ascent` page:
     - I can fill out and submit a form to log my climb.
   - So that I can track my climbing progress.

### View Ascent Logs

   - As a logged in user, I want to view a list of my logged ascents.
   - When I'm on the `/ascents` or `/users/:id/ascents` pages:
     - I can see a list of all my logged ascents.
   - So that I can review my climbing history.
   - As a logged in or logged out user, I want to view logged ascents on a specific route's page.
   - When I'm on the `/routes/:id` page:
     - I can see a list of ascents logged for that route.
   - So that I can see who has climbed it and how they did.

### Update Ascent Log

   - As a logged in user, I want to be able to edit the details of an ascent log.
   - When I'm on the `/manage-ascents` page:
     - I can click "Edit" to make changes to the ascent information.
   - So that I can correct or update my climbing records.

### Delete Ascent Log

   - As a logged in user, I want to delete an ascent log.
   - When I'm on the `/manage-ascents` page:
     - I can click "Delete" to permanently remove the ascent log.
   - So that I can remove incorrect or unwanted records.


