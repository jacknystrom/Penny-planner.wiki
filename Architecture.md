![Logo](https://github.com/user-attachments/assets/0b35fef3-203b-4704-b92d-0c69bae3eadf)

# Purpose

The purpose of the app is to enable users to save money effectively by offering savings challenges, tracking spending habits, and allowing personalized challenge creation. The architecture supports scalability, real-time data synchronization, and cross-platform functionality, ensuring a seamless experience for users. The frontend has the welcome screen which users can either login or signup which redirects them either to the login screen or the signup screen. If the user is signing up then it directs them to the onboarding page then the home page where as after logging in it redirects you to the home page. From there the user can either pick a challenge from the bottom sheet or create their own as well as check their completed challenges and editing their challenges so it can have a longer date or see the details of that challenge. The backend has the JSON schema for the tasks and the users as well as the authentication, notifications, analytics, and cloud functions.

# Architecture Diagram

![Architecture Diagram](https://github.com/jacknystrom/Penny-planner/blob/main/src/Archetecture%20Diagrham.png)

# Frontend Architecture

The Welcome screen is the first screen you see when you open the app. It includes navigation logic to transition to login or signup screens.

The Signup screen is for the users to sign up. It collects the authentication with firebase authentication collecting the email and password and navigates to the onboarding screen.

The Login screen is for the users to login. It uses the firebase authentication to authenticate the email and password then navigates to the home screen once the user is logged in.

The Onboarding screen is where the user inputs relevant data for the app for their profile. It updates the info in the backend user JSON file then navigates to the home page.

The Home screen holds most of the information, it has thee current challenges for the user and navigation to the pre-defined challenges, challenges the user can create, completed challenges, Plaid, and settings. It has navigation to other pages and bottom sheets, and the list view of the current challenges.

The Pre-defined Challenges screen has the pre-defined challenges on a bottom sheet. It updates the task JSON file from the back end with the new task for the user with the criteria for the challenge.

The Custom Challenges screen has the user input the name, how much they want to save for the challenge, a description for the challenge, and a date for this goal. It updates the task backend JSON file for the user and then navigates back to the home page.

The Completed screen has all the challenges the user has completed. This checks if the challenge is past its due date and shows those tasks that are past there due dates.

The Settings screen has all the settings the user can change. This updates the user's preferences in the backend and switches some of the settings of the app like notifications and light or dark mode.

The Details screen shows the details of the specific challenge. It queries the backend JSON file for the details, incrementing goal and time frame, final goal and time, name, description, and amount saved. It also updates the backend JSON file to update the incrementing goal date or final goal date.

The Challenge component shows the challenge name, progress, goal and current amount saved. This is quiring the backed JSON of the task to get the information.

# Backend Architecture

The backend has the authentication for users to signup and login, database where the JSON files are stored for the user and challenges, analytics for the metrics on the app, notifications that the app sends out, and cloud functions.