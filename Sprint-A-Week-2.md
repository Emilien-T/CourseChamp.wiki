# Create User Account

## Overview
**User Story**
* US015: As a user of CourseChamp, I would like to create an account in the CourseChamp System, so that I can rate and review my previous courses.

| Task   | Estimated Effort | Effort | Developer |
|--------|------------------|--------|-----------|
|Frontend| 3 | 3 | Evan |
|Backend | 2 | 3 | Karl |
|Testing | 2 | 2 | Emilien |

## Backend
### Create User Account - Admin Service Methods
| Method         | Description | Input Parameters | Output | Exception Handling |
|--------------|---------------------|---------------|--------|-----------------|
| getAllAdmins() |Service method to fetch all existing admins in the database| n/a | Returns all the admins from persistence layer | Throws HttpStatus.NOT_FOUND, "There are no admins in the system" if input is invalid. |
| getAdminByEmail()|Service method to fetch an existing admin with a specific email from the database | 'String email' | Return the updated instance | Throws HttpStatus.NOT_FOUND, "Admin not found." if input is invalid. |
| updateAdminAccount() | Service method that updates the admin's information in the database | 'Admin admin' | Throws _CourseChampException_ if admin does not exist. | createAdminAccount() | Service method to store a created admin in the database | 'Admin admin' | Return the persisted instance if successful |  Throws HttpStatus.CONFLICT, "Another account with this email already exists" if admin already exists. |




### Create User Account - User Service Methods
| Method | Description | Input Parameters | Output | Exception Handling |
|--------|-------------|------------------|--------|--------------------|
| getAllStudents() | Service method to fetch all existing students in the database | n/a | Returns studentRepository.findAll() | Throws HttpStatus.NOT_FOUND, "There are no students in the system" if input no students exist in the system. | 
| getStudentByEmail() | Service method to fetch an existing student with a specific email from the database | 'String email' | Returns student | Throws HttpStatus.NOT_FOUND, "Student not found." if student does not exist |
|createStudentAccount()| Service method to store a created student in the database | 'Student student' | Returns studentRepository.save(student) | Throws HttpStatus.CONFLICT, "Another account with this email already exists" | 


## Testing

### Create Admin Account Service Tests 
| Test | Description  |
|------|--------------|
| testCreateValidAdmin() | Test new user with unique info is creating an account|
| testCreateDuplicateEmailAdmin() | Verifies user does not register with an existing email |
| testCreateDuplicateUsernameAdmin() | Verifies user does not register with an existing username |
| testCreateEmptyEmailAdmin() | Verifies email is not empty |
| testCreateEmptyUsernameAdmin() | Verifies username is not empty |
| testCreateEmptyPasswordAdmin() |  Verifies password is not empty |

### Create Student Account Service Tests 
| Test | Description  |
|------|--------------|
| testCreateValidStudent() | Test new user with unique info is creating an account|
| testCreateDuplicateEmailStudent() | Verifies user does not register with an existing email |
| testCreateDuplicateUsernameStudent() | Verifies user does not register with an existing username |
| testCreateEmptyEmailStudent() | Verifies email is not empty |
| testCreateEmptyUsernameStudent() | Verifies username is not empty |
| testCreateEmptyPasswordStudent() |  Verifies password is not empty |

## Frontend
### Sign Up Landing Page
![image](https://github.com/Emilien-T/CourseChamp/assets/97850880/32943de4-a47c-4c79-ba58-a88c428dbb56)

The user is greeted by a welcome page with buttons that redirected them to pages for creating a student account and creating an admin account.

### Sign up for a Student Account
![image](https://github.com/Emilien-T/CourseChamp/assets/97850880/d49e5bad-b7f3-4e27-937d-86ee31f2e8fd)

The user enters their information into the corresponding fields to create an account. They input their email, username, password, and their major. Any error/success messages are displayed beneath the sign up button.

### Sign up for a Admin Account
![image](https://github.com/Emilien-T/CourseChamp/assets/97850880/ebeedbed-a0a2-42b6-b8a8-06ad68e8eaa0)

The user enters their information into the corresponding fields to create an account. They input their email, username, and password. Any error/success messages are displayed beneath the sign up button.

# Log in to Existing User Account
## Overview
**User Story**
* US016: As a user of CourseChamp, I would like to log in to my account with my credentials, so that I can delete, edit, view, and manage my posts.

| Task   | Estimated Effort | Effort | Developer |
|--------|------------------|--------|-----------|
|Frontend| 3 | 3 | Bilar |
|Backend | 3 | 2 | Walid |
|Testing | 2 | 2 | Adam |


## Backend
### Login User Service Methods
| Method            | Description                                            | Input Parameters                       | Output         | Exception Handling                                   |
|-------------------|--------------------------------------------------------|----------------------------------------|----------------|------------------------------------------------------|
| `loginIntoAdmin`  | Service method to verify that email and password match | `String email`, `String password`      | Admin object   | Throws `CourseChampException` if login fails.        |
| `loginIntoStudent`| Service method to verify that email and password match | `String email`, `String password`      | Student object | Throws `CourseChampException` |


## Testing
### Login User Service Tests 
| Test               | Description                                                   |
|--------------------|---------------------------------------------------------------|
| `testLoginIntoStudent()` | Verifies that the provided student email and password match. |
| `testLoginIntoAdmin()` | Ensures that the provided admin email and password are correct. |




## Frontend
![image](https://github.com/Emilien-T/CourseChamp/assets/125670903/37bc6f68-3e7a-411a-8ae2-ec21cf26cfe6)

The image displays a login interface with a clean and minimalistic design, predominated by shades of green and grey. On the left side of the page, there's a login form with a heading that reads "Let's Pick Up Where We Left Off." Below the heading, there are two text fields labeled "Email:" and "Password:", each accompanied by a blank input box where users can enter their information. Underneath the input boxes, there's a "Log In" button for submitting the credentials.

Below the "Log In" button, there is a text link that states "Don't have an account? Sign Up," suggesting an option for new users to create an account.


# Add a Course
## Overview
**User Story**
* US019: As an admin of the website, I would like to add courses on the website so that I can keep the course pool available for users up-to-date.

| Task   | Estimated Effort | Effort | Developer |
|--------|------------------|--------|-----------|
|Frontend| 3 | 3 | Marc |
|Backend | 2 | 2 | Karim |
|Testing | 2 | 2 | Sofia|

## Backend
### Course Service Methods
| Method             | Description                                                                                                  | Input Parameters                                  | Output                    | Exception Handling                                       |
|--------------------|--------------------------------------------------------------------------------------------------------------|---------------------------------------------------|---------------------------|-----------------------------------------------------------|
| `getAllCourses`    | Service method to fetch all existing courses in the database.                                                | None                                              | `Iterable<Course>`        | Throws `CourseChampException` with `HttpStatus.NOT_FOUND` if no courses exist.         |
| `getCourseByCode`  | Service method to fetch an existing course with a specific course code from the database.                    | `String courseCode`                               | `Course`                  | Throws `CourseChampException` with `HttpStatus.NOT_FOUND` if the course does not exist. |
| `createCourse`     | Service method to store a created course in the database.                                                    | `Course course`                                   | `Course`                  | Throws `CourseChampException` with `HttpStatus.CONFLICT` if a course with the same code already exists. |
| `verifyCourse`     | Service method to verify if a course exists based on its department and course number.                       | `String department`, `int courseNumber`           | `Course`                  | Throws `CourseChampException` with `HttpStatus.NOT_FOUND` if the course does not exist. |




## Testing
### XXX Service Tests 
| Test | Description  |
|------|--------------|
| testAdminAddsNewCourse() | Verifies new course is created by admin |
| testAttemptsToAddDuplicateCourse() | Tests if course with same course already exists|
| testCreateIncompleteDetailsCourse() | Verifies if there are any incomplete details |
| testInvalidCourseNumberTest() | Verifies course number is valid |
| testInvalidDepartmentTest() | Verifies department is valid |


## Frontend
* insert image
Description