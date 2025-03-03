# API Endpoints Documentation  

## 🚀 Trips  

### 📌 Get All Trips  
**GET** `/api/trips`  
- Retrieves all **public trips** and the **authenticated user's private trips**.  
- **Authorization:** ✅ Required  

### 📌 Get a Single Trip  
**GET** `/api/trips/:tripId`  
- Fetches details of a **specific trip** by its ID.  
- **Authorization:** ✅ Required for private trips  

### 📌 Create a New Trip  
**POST** `/api/trips`  
- Creates a **new trip** with the provided details.  
- **Request Body:**  
  ```json
  {
    "name": "Trip Name",
    "destination": "Destination",
    "start_date": "YYYY-MM-DD",
    "end_date": "YYYY-MM-DD",
    "description": "Trip details",
    "is_private": true
  }
  ```
- **Authorization:** ✅ Required  

### 📌 Update a Trip  
**PUT** `/api/trips/:tripId`  
- Updates an **existing trip’s details**.  
- **Request Body:** (Same as trip creation)  
- **Authorization:** ✅ Required (User must own the trip)  

### 📌 Delete a Trip  
**DELETE** `/api/trips/:tripId`  
- Deletes a **specific trip**.  
- **Authorization:** ✅ Required (User must own the trip)  

---

## 🎯 Activities  

### 📌 Get Activities for a Trip  
**GET** `/api/trips/:tripId/activities`  
- Retrieves **all activities** associated with a **specific trip**.  
- **Authorization:** ✅ Required (Only visible for public trips or trips owned by the user)  

### 📌 Add an Activity to a Trip  
**POST** `/api/trips/:tripId/activities`  
- Adds a **new activity** to a **specific trip**.  
- **Request Body:**  
  ```json
  {
    "name": "Activity Name",
    "category": "Adventure",
    "location": "Activity Location",
    "start_time": "YYYY-MM-DDTHH:MM:SS"
  }
  ```
- **Authorization:** ✅ Required (User must own the trip)  

### 📌 Update an Activity  
**PUT** `/api/activities/:activityId`  
- Updates the details of a **specific activity**.  
- **Request Body:** (Same as activity creation)  
- **Authorization:** ✅ Required (User must own the activity)  

### 📌 Delete an Activity  
**DELETE** `/api/activities/:activityId`  
- Deletes a **specific activity**.  
- **Authorization:** ✅ Required (User must own the activity)  

