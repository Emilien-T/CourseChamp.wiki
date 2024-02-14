## Domain Model
![image](https://github.com/Emilien-T/CourseChamp/assets/64062554/0434516d-7e7c-45aa-85bb-d0bbfd8df629)

## Classes and Their Functions
| Class | Description |
| ----- | ----------- |
| **Account** | Stores user account information with attributes for email, username, and password. |
| **Admin** | Inherits from the Account class. Admins have administrative privileges, such as managing content and user accounts. |
| **Student** | A subclass of Account, representing students. Each student has an account and is associated with a Major enumeration. |
| **Course** | Contains information about courses, including department, courseCode, name, description, and syllabus. Linked to Corequisite and Prerequisite for course dependencies. |
| **CourseOffering** | Represents specific instances of a course in a particular semester (e.g., ECSE 324 Fall 2023). Includes id and semester. |
| **Professor** | Stores information about professors, including id and name. Linked to CourseOffering to indicate teaching assignments. |
| **Review** | Holds student reviews for courses, including a rating and text. Linked to Vote and Tag classes for voting and categorization. |
| **Vote** | Attached to Review, allowing students to vote on review helpfulness. Contains an id and a boolean type indicating upvote or downvote. |
| **Tag** | Related to Review, used for tagging reviews with keywords or categories. Each Tag has an id and description. |


## Enumerations
Major : This enumeration indicates whether the student is in Electrical, Computer, or Software engineering.

## Assumptions and Justifications 
Each account will be uniquely identified by their email or username, ensuring that there is no duplication.
<br>
<br>
Moderation Assumption: Given the existence of an Admin class, it's assumed that the content (reviews, tags, etc.) will be moderated to maintain the quality and reliability of the information provided.
<br>
<br>
Security Assumption: Passwords are included in the Account class but in a real-world application, they would be encrypted, and potentially not even directly stored in the database (instead, a hash would be stored).