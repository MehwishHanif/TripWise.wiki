# Redux State

This document describes the structure and example data of the Redux state for a travel planning application.

## State Structure

The state is organized into the following top-level keys:

*   **session:** Contains information about the currently logged-in user.
*   **trips:**  A dictionary of travel trips, keyed by trip ID.
*   **activities:** A dictionary of activities, keyed by activity ID.
*   **ui:**  Contains UI-related state, such as loading status and errors.

## Example State Data

```json
{
  "session": {
    "user": {
      "id": "1",
      "username": "MehwishHanif",
      "firstName": "Mehwish",
      "lastName": "Hanif",
      "email": "mehwish@example.com",
      "tripIds": ["1", "2"],
      "createdAt": "2024-02-01T12:00:00Z",
      "updatedAt": "2024-02-10T15:30:00Z"
    }
  },
  "trips": {
    "1": {
      "id": "1",
      "name": "Hawaii Vacation",
      "userId": "1",
      "destination": "Hawaii",
      "description": "A relaxing beach vacation in Hawaii with fun activities.",
      "startDate": "2024-06-10T00:00:00Z",
      "endDate": "2024-06-20T23:59:59Z",
      "isPrivate": true,
      "activityIds": ["101", "102"],
      "createdAt": "2024-02-05T14:20:00Z",
      "updatedAt": "2024-02-10T16:45:00Z",
      "participantIds": []
    },
    "2": {
      "id": "2",
      "name": "Paris Getaway",
      "userId": "1",
      "destination": "Paris",
      "description": "A romantic getaway exploring the city of lights.",
      "startDate": "2024-09-15T00:00:00Z",
      "endDate": "2024-09-25T23:59:59Z",
      "isPrivate": false,
      "activityIds": [],
      "createdAt": "2024-02-07T10:00:00Z",
      "updatedAt": "2024-02-12T08:15:00Z"
    }
  },
  "activities": {
    "101": {
      "id": "101",
      "tripId": "1",
      "name": "Snorkeling",
      "category": "Adventure",
      "location": "Hanauma Bay, Oahu",
      "notes": "Bring sunscreen and underwater camera.",
      "startTime": "2024-06-11T10:00:00Z",
      "endTime": "2024-06-11T12:00:00Z",
      "createdAt": "2024-02-08T09:30:00Z",
      "updatedAt": "2024-02-10T10:45:00Z"
    },
    "102": {
      "id": "102",
      "tripId": "1",
      "name": "Beach Party",
      "category": "Nightlife",
      "location": "Waikiki Beach",
      "notes": "Live music and fire show at sunset.",
      "startTime": "2024-06-12T20:00:00Z",
      "endTime": "2024-06-12T23:00:00Z",
      "createdAt": "2024-02-09T18:15:00Z",
      "updatedAt": "2024-02-11T14:50:00Z"
    }
  },
  "ui": {
    "loading": false,
    "error": null
  }
}