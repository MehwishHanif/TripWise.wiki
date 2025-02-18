# TripWise App Features

This document outlines the features for the TripWise app, categorized by MVP (Minimum Viable Product), Post-MVP, and Bonus features.

## MVP Features

The MVP focuses on core trip and activity management for individual users.

### Trips (CRUD)

*   **Create:** Users can create new trips, specifying details such as:
    *   Destination
    *   Start Date
    *   End Date
*   **Read (View):** Users can view details of existing trips.
*   **Update (Edit):** Users can modify details of existing trips.
*   **Delete:** Users can delete trips.

### Activities (CRUD, Linked to Trips)

*   **Create:** Users can add activities to specific trips, including:
    *   Activity Name
    *   Date
    *   Time
    *   Location
    *   Description (optional)
*   **Read (View):** Users can view details of activities within a trip.
*   **Update (Edit):** Users can modify details of activities.
*   **Delete:** Users can delete activities.  Activities are linked to trips.

## Post-MVP Features

These features will be added after the MVP launch to enhance collaboration and social aspects.

### Comments (CRUD)

*   **Create:** Users can add comments to trips for discussion.
*   **Read (View):** Users can view comments on trips.
*   **Update (Edit):** Users can edit their own comments.
*   **Delete:** Users can delete their own comments.

### Friends (CRUD)

*   **Create:** Users can add other users as friends.
*   **Read (View):** Users can view their friend list.
*   **Update (Edit):** Users can manage their friend list (e.g., remove friends).
*   **Delete:** Users can remove friends from their list.  This will enable inviting friends to trips for collaborative planning.

## Bonus Features

These are additional features that will be considered after the core functionality is implemented.

### Friend Chat (WebSockets)

*   Real-time chat functionality between friends.
*   Ability to send messages.
*   Integration with friend list and trip collaboration features.  This allows users to easily communicate about trip plans.  Implemented using WebSockets for a more interactive experience.

### Expense Tracking

*   **Create:** Users can log shared trip expenses.
*   **Read (View):** Users can view expense logs for a trip.
*   **Update (Edit):** Users can edit expense entries.
*   **Delete:** Users can delete expense entries.
*   **Automatic Calculation:** The app will automatically calculate the share each participant owes, based on logged expenses.