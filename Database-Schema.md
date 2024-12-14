![Logo](https://github.com/user-attachments/assets/0b35fef3-203b-4704-b92d-0c69bae3eadf)

# Purpose: 

The app's Firestore database is organized into two primary collections: Users and Tasks, with a relational structure implemented through reference fields.

# Database Diagram: 

![Users](https://github.com/jacknystrom/Penny-planner/blob/main/src/DatabaseUser.png)

![Tasks](https://github.com/jacknystrom/Penny-planner/blob/main/src/DatabaseTask.png)

# Collections and Documents:

**Users Collection**

Document ID:

Each document in the Users collection represents a unique user, identified by a uid.

**Tasks Collection**

Document ID:

Each document in the Tasks collection represents a task created by a user.

# Fields and Data Types: 

**Users Collection**

Fields:

age (number): The age of the user.

created_time (timestamp): The timestamp when the user was created in the system.

display_name (string): The name displayed for the user.

email (string): The user's email address.

nps (boolean): A flag indicating whether the user participates in Net Promoter Score (NPS) surveys.

nps_score (number): The user's NPS score, if applicable.

nps_text_response (string): The textual feedback provided by the user for the NPS survey.

preferred_progress_bar (string): The user's preference for a specific progress bar style or type.

type_of_income (string): The user's income category or type.

uid (string): A unique identifier for the user, used to link related data.

**Tasks Collection**

Fields:

amount_saved (number): The amount saved toward the task's goal.

complete (boolean): A flag indicating whether the task is completed.

description (string): A brief description of the task.

due_date (timestamp): The task's deadline.

goal_savings (number): The financial goal for the task.

last_edited (timestamp): The timestamp of the last edit to the task.

owner (/Users/ reference): A reference to the corresponding user in the Users collection.

pointsadded (boolean): A flag indicating whether points have been added for completing the task.

project_name (string): The name of the project or category associated with the task.

time_created (timestamp): The timestamp when the task was created.

# JSON Schema: 
305Soft standard JSON schema

**Users JSON Schema**

{

  "age": "number",

  "created_time": "timestamp",
  
  "display_name": "string",

  "email": "string",

  "nps": "boolean",

  "nps_score": "number",

  "nps_text_response": "string",

  "preferred_progress_bar": "string",

  "type_of_income": "string",

  "uid": "string"

}


**Task JSON Schema**

{

  "amount_saved": "number",

  "complete": "boolean",

  "description": "string",

  "due_date": "timestamp",

  "goal_savings": "number",

  "last_edited": "timestamp",

  "owner": "/Users/reference",

  "pointsadded": "boolean",

  "project_name": "string",

  "time_created": "timestamp"

}