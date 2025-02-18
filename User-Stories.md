
# TripWise App User Stories

This document contains the user stories for the TripWise app, focusing on the MVP features: Trips and Activities.  Each section below corresponds to a specific screen or interaction.

# User Authentication Features

## Sign Up

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

**When I'm on the `/signup` page:**

*   I would like to be able to enter my email, username, first name, last name and preferred password on a clearly laid out form.
*   I would like the website to log me in upon successful completion of the sign-up form, so that I can seamlessly access the site's functionality.

**When I enter invalid data on the sign-up form:**

*   I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

## Log In

As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

**When I'm on the `/login` page:**

*   I would like to be able to enter my email and password on a clearly laid out form.
*   I would like the website to log me in upon successful completion of the log-in form, so that I can seamlessly access the site's functionality.

**When I enter invalid data on the log-in form:**

*   I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password), so that I can try again without needing to refill forms I entered valid data into.

## Demo User

As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.

**When I'm on either the `/signup` or `/login` pages:**

*   I can click on a Demo User button to log me in and allow me access as a normal user, so that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.

**While on any page of the site:**

*   I can log out of my account and be redirected to the landing page with visible buttons to login or signup, so that I can easily log out to keep my information secure.



## Home

*   **View Upcoming Trips:**
    *   **As a**  logged-in user,
        **When I'm on the** Home/Dashboard screen,
        **I want to** see a list of my upcoming trips, displayed as cards showing the Trip Name, Destination, and Dates,
        **So that** I can quickly access and manage my travel plans.

*   **Create New Trip:**
    *   **As a** logged-in user,
        **When I'm on the** Home/Dashboard screen,
        **I want to** be able to tap the "+" button,
        **So that** I can create a new trip.

*   **Navigate to Trip Details:**
    *   **As a** logged-in user,
        **When I'm on the** Home/Dashboard screen,
        **I want to** be able to tap on a trip card,
        **So that** I can view the details of that trip on the Trip Details screen.

*   **Delete Trip:**
    *   **As a** logged-in user,
        **When I'm on the** Home/Dashboard screen,
        **I want to** be able to have the option to delete a trip (e.g., via a long press or swipe action on a trip card),
        **So that** I can remove trips that are no longer relevant.


## Create/Edit Trip 

*   **Enter Trip Details:**
    *   **As a** logged-in user,
        **When I'm on the** Create/Edit Trip screen,
        **I want to** be able to enter the Trip Name, Destination, Start Date, End Date, and an optional Description,
        **So that** I can provide all the necessary details for my trip.

*   **Save Trip:**
    *   **As a** logged-in user,
        **When I'm on the** Create/Edit Trip screen,
        **I want to** be able to tap the "Save" button,
        **So that** my new trip is created (or existing trip is updated) and I'm returned to the Home/Dashboard screen.

*   **Cancel Trip Creation/Editing:**
    *   **As a** logged-in user,
        **When I'm on the** Create/Edit Trip screen,
        **I want to** be able to tap the "Cancel" button,
        **So that** I can discard any changes and return to the Home/Dashboard screen without creating/updating a trip.


## Trip Details 

*   **View Trip Overview:**
    *   **As a** logged-in user,
        **When I'm on the** Trip Details screen,
        **I want to** see the Trip Name, Destination, Dates, and Description (if available),
        **So that** I can review all the important information about my trip.

*   **View Activities:**
    *   **As a** logged-in user,
        **When I'm on the** Trip Details screen,
        **I want to** see a list of activities associated with that trip, showing the Activity Name, Date/Time, and Description (if available),
        **So that** I can quickly see what's planned for my trip.

*   **Add New Activity:**
    *   **As a** logged-in user,
        **When I'm on the** Trip Details screen,
        **I want to** be able to tap the "+" button (floating above the activity list),
        **So that** I can add a new activity to the current trip.

*   **Edit Trip:**
    *   **As a** logged-in user,
        **When I'm on the** Trip Details screen,
        **I want to** be able to tap the "Edit Trip" button,
        **So that** I can modify the trip details on the Create/Edit Trip screen.

*   **Edit Activity:**
    *   **As a** logged-in user,
        **When I'm on the** Trip Details screen,
        **I want to** be able to tap on an activity in the list,
        **So that** I can edit the details of that activity on the Create/Edit Activity screen.

*   **Delete Activity:**
    *   **As a** logged-in user,
        **When I'm on the** Trip Details screen,
        **I want to** be able to have the option to delete an activity (e.g., via a long press or swipe action on an activity in the list),
        **So that** I can remove activities that are no longer relevant.


## Create/Edit Activity 

*   **Enter Activity Details:**
    *   **As a** logged-in user,
        **When I'm on the** Create/Edit Activity screen,
        **I want to** be able to enter the Activity Name, Date, Time, Location, and an optional Description,
        **So that** I can provide all the necessary details for the activity.

*   **Save Activity:**
    *   **As a** logged-in user,
        **When I'm on the** Create/Edit Activity screen,
        **I want to** be able to tap the "Save" button,
        **So that** my new activity is created (or existing activity is updated) and I'm returned to the Trip Details screen.

*   **Cancel Activity Creation/Editing:**
    *   **As a** logged-in user,
        **When I'm on the** Create/Edit Activity screen,
        **I want to** be able to tap the "Cancel" button,
        **So that** I can discard any changes and return to the Trip Details screen without creating/updating an activity.