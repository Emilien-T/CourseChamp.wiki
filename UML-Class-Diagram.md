## Domain Model
![image](https://github.com/Emilien-T/CourseChamp/assets/64062554/0434516d-7e7c-45aa-85bb-d0bbfd8df629)

## Classes and Their Functions
| Class | Description | Attributes | Relationships |
| ----- | ----------- | ---------- | ------------- |
| **Account** | Stores user account information. | email: String, <br> username: String, <br> password: String | Parent to `Admin`, `Student` |
| **Admin** | Inherits from the Account class. Has administrative privileges. | Inherits Account attributes | Subclass of `Account` |
| **Student** | A subclass of Account, representing students with an account. | major: Major | Subclass of `Account` |
| **Course** | Contains course details. | department: String, <br> courseCode: int, <br> name: String, <br> description: String, <br> syllabus: String | Has `Corequisites` and `Prerequisites`; <br> Offerings are instances of `CourseOffering` |
| **CourseOffering** | Represents specific semester offerings of a course. | id: int, <br> semester: String | Instance of `Course`; <br> Taught by `Professor` |
| **Professor** | Stores information about professors. | id: int, <br> name: String | Teaches multiple `CourseOffering` |
| **Review** | Holds student reviews for courses. | id: int, <br> rating: int, <br> text: String | Has `Votes`; <br> Can have multiple `Tags` |
| **Vote** | Allows students to vote on reviews. | id: int, <br> type: boolean | Cast on `Review` |
| **Tag** | Used for tagging reviews. | id: int | Attached to `Review`; <br> Categorized by `TagType` |
| **TagType** | Represents categories or keywords for tagging reviews. | id: int, <br> description: String | Categorizes `Tag` |


## Enumerations

| Enumeration | Description | Values |
| ----------- | ----------- | ------ |
| **Major** | Indicates the field of engineering a student is specializing in. | Electrical, Computer, Software |

## Assumptions and Justifications 

| Assumption Category | Assumption | Justification |
| ------------------- | ---------- | ------------- |
| Unique Identification | Each account is uniquely identified by their email or username. | Ensures no duplication of accounts and allows for precise identification of users. |
| Moderation | The content will be moderated by admins. | Maintains the quality and reliability of information provided in reviews and tags. |
| Security | Passwords are included in the Account class. | In practice, passwords would be encrypted and stored as hashes to enhance security. |
