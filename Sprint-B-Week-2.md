# Update a Course 

## Overview
**User Story**
* US004:  As an admin of the website, I would like update a course's information, so that general information about a course, reviews and a space to write reviews are in the same place and up to date.

| Task   | Estimated Effort | Effort | Developer |
|--------|------------------|--------|-----------|
|Frontend| 1 | 1 | Marc |
|Backend | 3 | 1 | Evan |
|Testing | 2 | 1 | Adam |
|Gherkin | 2 | 2 | Bilar & Walid |
## Backend
### Update a Course Service Methods
| Method        | Description                                                                                               | Input Parameters                                  | Output    | Exception Handling |
|---------------|-----------------------------------------------------------------------------------------------------------|---------------------------------------------------|-----------|---------------------|
| `updateCourse` | Updates the details of an existing course based on the provided course code. | `String courseCode, Course updatedCourse` | `Course` | - Throws `CourseChampException` with `HttpStatus.BAD_REQUEST` if the updated course's syllabus is null or empty.<br>- Throws `CourseChampException` with `HttpStatus.BAD_REQUEST` if another course with the same name already exists.<br>- Throws `CourseChampException` with `HttpStatus.NOT_FOUND` if the course to be updated is not found. |

## Testing
### Edit Course Service Tests 
| Test                              | Description                                                                                      |
|-----------------------------------|--------------------------------------------------------------------------------------------------|
|`testAdminUpdatesCourse()`|Admin updates course successfully|
|`testAdminAttemptsToUpdateNonExistentCourse()`| Admin attempts to update a course that does not exist |



## Frontend

# Update Course Component

The Update Course component was created in the same intended theme as all other pages. As can be seen below, the Department, Course Number, Course Name and Description must be inputted by the user (admin). An update button is present to push changes to the backend. The structure of this page is similar to that of the "Create Course" page, but its functionality, and hence connection to the backend is different, given both pages' different purposes.

![Screenshot 2024-03-24 at 7 15 08 PM](https://github.com/Emilien-T/CourseChamp/assets/35665579/23947b38-918d-434f-ab02-3ac27f0be8b0)


## Overview
**User Story**
* US005: As an admin of the website, I would like to delete courses on the website, so that I can keep the course pool available for users up-to-date.

| Task   | Estimated Effort | Effort | Developer |
|--------|------------------|--------|-----------|
|Frontend| 1 | 3 | Karim |
|Backend | 3 | 2 | Karl |
|Testing | 2 | 2 | Sofia |
|Gherkin | 2 | 2 | Emilien |

## Backend
### Delete a Course Service Methods
| Method         | Description | Input Parameters | Output | Exception Handling |
|----------------|-------------|------------------|--------|--------------------|
| `deleteCourse` | Deletes a course identified by its course code. It first checks if the course exists. If it doesn't, an exception is thrown. If the course is a prerequisite for other courses, an exception is thrown to prevent its deletion. Otherwise, the course is deleted from the repository. | `String courseCode` | `void` | - Throws `CourseChampException` with `HttpStatus.NOT_FOUND` if the course does not exist.<br>- Throws `CourseChampException` with `HttpStatus.BAD_REQUEST` if the course is a prerequisite for other courses. |



## Testing
### Delete Course Service Tests 
| Test                                    | Description                                                                                      |
|-----------------------------------------|--------------------------------------------------------------------------------------------------|
| `testSuccessfulDeletion()`              | Tests the successful deletion of a course. Verifies that the course is correctly found and then deleted from the repository. The deletion is confirmed by verifying that the repository's `deleteById` method is called once. |
| `testDeleteNonExistingCourse()`         | Tests the scenario where an attempt is made to delete a non-existing course. It checks that a `CourseChampException` is thrown with `HttpStatus.NOT_FOUND`, and confirms the exception's message is appropriate for the context of a non-existing course. |
| `testDeleteCourseWithPrerequisites()`   | Tests the case of attempting to delete a course that is a prerequisite for other courses. It verifies that a `CourseChampException` is thrown with `HttpStatus.BAD_REQUEST`, and the exception's message indicates the reason related to course prerequisites. |


## Frontend

# Delete Course Component

