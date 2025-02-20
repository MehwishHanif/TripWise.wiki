## API Endpoints

### Trips

*   **GET /api/trips:** Get all trips (public and user's private trips)
*   **GET /api/trips/:tripId:** Get a single trip by ID
*   **POST /api/trips:** Create a new trip
*   **PUT /api/trips/:tripId:** Update a trip
*   **DELETE /api/trips/:tripId:** Delete a trip

### Activities

*   **GET /api/trips/:tripId/activities:** Get activities for a trip
*   **POST /api/trips/:tripId/activities:** Add an activity to a trip
*   **PUT /api/activities/:activityId:** Update an activity
*   **DELETE /api/activities/:activityId:** Delete an activity
