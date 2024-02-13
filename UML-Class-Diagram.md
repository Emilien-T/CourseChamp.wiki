## Domain Model
![image](https://github.com/Emilien-T/CourseChamp/assets/64062554/0434516d-7e7c-45aa-85bb-d0bbfd8df629)

<hr>
## Classes and Their Functions
<br>
<br>
Account: This class stores user account information. It has attributes for email, username, and password. An assumption here is that each account will be uniquely identified by their email or username, ensuring that there is no duplication.
</h2>
<br>
<br>
Admin: Inherits from the Account class. This class has administrative privileges for the system, such as managing content and user accounts.
<br>
<br>
Student: A subclass of Account, which means every student has an account. The major attribute is associated with a Major enumeration.
<br>
<br>
Course: Contains information about each course, such as department, courseCode, name, description, and syllabus. The class is related to Corequisite and Prerequisite which are self-associations indicating the courses that must or can be taken together with or before this course, respectively.
<br>
<br>
CourseOffering: Represents specific instances of a course, meaning a particular semester offering (E.g: ECSE 324 Fall 2023). It has an id and semester.
<br>
<br>
Professor: Stores information about professors with id and name. It's related to CourseOffering, indicating that professors teach specific course offerings.
<br>
<br>
Review: Holds student reviews for courses with a rating and text. It's linked to a Vote and Tag class, suggesting that reviews can be voted on and tagged for categorization.
<br>
<br>
Vote: Attached to Review, it allows students to vote on the helpfulness of a review. It contains an id and a type indicating the nature of the vote, which could be upvote or downvote, hence the boolean type assumed for it.
<br>
<br>
Tag: Related to Review, this class appears to be used for tagging reviews with certain keywords or categories, with each Tag having an id and description.
<hr>

## Enumerations
TagType: This enumeration defines different types of tags (like 'Bird Course', 'Course from Hell', etc.)
Major : This enumeration indicates whether the student is in Electrical, Computer, or Software engineering.

## Assumptions and Justifications 
Each account will be uniquely identified by their email or username, ensuring that there is no duplication.
<br>
<br>
Moderation Assumption: Given the existence of an Admin class, it's assumed that the content (reviews, tags, etc.) will be moderated to maintain the quality and reliability of the information provided.
<br>
<br>
Security Assumption: Passwords are included in the Account class but in a real-world application, they would be encrypted, and potentially not even directly stored in the database (instead, a hash would be stored).