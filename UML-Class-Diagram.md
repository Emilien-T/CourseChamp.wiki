## Domain Model
![image](https://github.com/Emilien-T/CourseChamp/assets/64062554/0434516d-7e7c-45aa-85bb-d0bbfd8df629)

## Classes and Their Functions
| Class | Description | Attributes | Relationships |
| ----- | ----------- | ---------- | ------------- |
| **Account** | Stores user account information. | email: String, <br> username: String, <br> password: String | Inherits to `Admin`, `Student` |
| **Admin** | Inherits from the Account class. Has administrative privileges. | Inherits Account attributes | - |
| **Student** | A subclass of Account, representing students with an account. | major: Major | Inherits from `Account` |
| **Course** | Contains course details. | department: String, <br> courseCode: int, <br> name: String, <br> description: String, <br> syllabus: String | Linked to `Corequisite`, `Prerequisite`, `CourseOffering` |
| **CourseOffering** | Represents specific semester offerings of a course. | id: int, <br> semester: String | Linked to `Professor`, `Course` |
| **Professor** | Stores information about professors. | id: int, <br> name: String | Teaches `CourseOffering` |
| **Review** | Holds student reviews for courses. | id: int, <br> rating: int, <br> text: String | Linked to `Vote`, `Tag` |
| **Vote** | Allows students to vote on reviews. | id: int, <br> type: boolean | Attached to `Review` |
| **Tag** | Used for tagging reviews. | id: int | Linked to `Review` |
| **TagType** | Represents categories or keywords for tagging reviews. | id: int, <br> description: String | Categorizes `Tag` |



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