![Logo](https://github.com/user-attachments/assets/0b35fef3-203b-4704-b92d-0c69bae3eadf)

# Purpose: 
Detail the structure of the Firestore database used in the app.
# Database Diagram: 
Visual representation of the collections and documents.
# Collections and Documents:
 Description of each collection and the structure of its documents.
# Fields and Data Types: 
Details of the fields within each document, including data types and any relationships between collections.
# JSON Schema: 
305Soft standard JSON schema

**Users JSON Schema**

age
(number)

created_time
(timestamp)

display_name
(string)

email
(string)

nps
(boolean)

nps_score
(number)

nps_text_response
(string)

preferred_progress_bar
(string)

type_of_income
(string)

uid

**Task JSON Schema**

amount_saved
(number)

complete
(boolean)

description
(string)

due_date
(timestamp)

goal_savings
(number)

last_edited
(timestamp)

owner
/Users/
(reference)

pointsadded
(boolean)

project_name
(string)

time_created
(timestamp)