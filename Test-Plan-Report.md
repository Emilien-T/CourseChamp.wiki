## Gherkin Acceptance Tests

**Testing Instructions:** 
## Step Definitions

### Create Course Step Definition

| Method | Annotation | Description |
| ------ | ---------- | ----------- |
| the_admin_is_logged_in_and_on_the_page | @Given | Specifies the context that the admin user is logged in and located on a specific page within the application, ready to perform an action. |
| noCourseWithDepartmentAndCourseNumberExistsInTheCoursePool | @When | Defines the condition where a course with a given department and course number does not already exist in the system. |
| theAdminAddsANewCourseWithDepartmentCourseNumberAndCourseDescription | @When | Describes the action the admin takes to add a new course with the specified department abbreviation, course number, and course name. |
| theSystemShouldConfirmTheSuccessfulAddition | @Then | Confirms that the system acknowledges the successful addition of the course by checking the response content. |
| theCourseAppearsInTheCoursePool | @And | Ensures that after the addition, the new course is actually present in the course pool by querying the course repository. |
| theSystemShouldDisplayAnErrorMessage | @Then | Validates that the system shows an appropriate error message in the response when an exception occurs. |
| theCourseShouldNotBeAddedToTheCoursePool | @Then | Checks to ensure that if an error has occurred, the course has not been added to the course pool. |

Each method in this class is linked with a Cucumber step definition through annotations. The methods are executed depending on the steps defined in the Cucumber feature files. This table serves as a reference for understanding the purpose and functionality of the steps in the `CreateCourseStepDefinition` class.

### Create Review Step Definition

| Method | Annotation | Description |
| ------ | ---------- | ----------- |
| LoggedInSystemWithUsernameInSystem | @Given | Verifies that a user is logged into the system with a specified username. This step sets the context for the test, ensuring that the action is performed by an identified user. |
| LeaveReviewStepDefinition | @When | Represents the action of a user attempting to leave a review. It takes parameters for rating, review content, course number, and department, and then invokes the method to create a review. |
| CheckIfSystemContainsReview | @Then | Checks if the review has been successfully added to the system. It verifies that the system contains a review with a specific username, rating, content, and course information. |

This table serves as a guide to understand the functionality and purpose of the methods within the `CreateReviewStepDefinition` class. Each method corresponds to a specific step in the feature file and plays a role in the scenario of creating a review in the system.

### Create User Step Definition

| Method | Annotation | Description |
| ------ | ---------- | ----------- |
| NoAccountWithEmailAndUsernameInSystem | @Given | Checks if there is no existing account with the given email and username in the system. This step sets up the initial condition for a scenario where a new account is about to be created. |
| AnAccountWithEmailExistInSystem | @Given | Prepares the scenario where an account with the specified email already exists in the system. This is used to simulate the condition of email uniqueness violation. |
| AnAccountWithUsernameExistInSystem | @Given | Sets up a scenario where an account with a given username already exists. This helps in testing the uniqueness requirement for usernames in the system. |
| RegisterUserStepDefinition | @When | Describes the action of a new user attempting to register in the system with an email, username, and password. This is the primary action that the test scenario is built around. |
| CheckIfUserExists | @Then | Verifies that a user account with the given email, username, and password exists in the system after the registration process. This is to confirm that the account creation was successful. |
| CheckForErrorMessage | @Then | Checks for the presence of a specific error message in the system, used to validate the handling of scenarios where account creation fails due to various constraints. |

This table serves as a comprehensive guide to understanding the methods and their roles within the `CreateUserStepDefinition` class. Each method corresponds to a step in a Cucumber feature file, contributing to the overall scenario of user account creation and validation.

### Login Step Definition

| Method | Annotation | Description |
| ------ | ---------- | ----------- |
| NoAccountWithEmailAndUsernameInSystem | @Given | Prepares the scenario by ensuring that an account with the specified email, username, and password exists in the system. This sets the stage for testing the login functionality. |
| LoginUserStepDefinition | @When | Describes the action where a user attempts to log in using an email and password. This is the core action for the login feature being tested. |
| CheckIfUserIsLoggedIn | @Then | Validates the result of the login attempt. It checks if the login process successfully returns the username, confirming a successful login into the system. |

This table provides a clear understanding of the methods within the `LoginStepDefinition` class, each linked to a specific step in the corresponding Cucumber feature file. It outlines the process of setting up a test account, attempting to log in, and verifying the success of that login.

### View Review Step Definition

| Method | Annotation | Description |
| ------ | ---------- | ----------- |
| UserOnCourseDetailsPage | @Given | Sets the initial state by confirming that the user is on the course details page for a specified course. This step ensures the correct context for the review viewing tests. |
| theUserNavigatesToTheReviewsSection | @When | Describes the user action of navigating to the reviews section on the course details page. This step simulates user interaction required to view reviews. |
| theUserSelectsOptionToUpvoteReview | @When | Simulates the user action of selecting the option to upvote a specific review based on its details. |
| theUserSelectsOptionToUpvoteSameReviewAgain | @When | Represents the user attempting to upvote the same review again, typically to check if the system prevents duplicate upvotes. |
| theUserSelectsOptionToDownvoteReview | @When | Describes the user action of selecting the option to downvote a review, based on specific review details. |
| theUserSelectsOptionToRemoveDownvoteFromReview | @When | Simulates the user action of removing a downvote from a specific review. |
| theUserShouldSeeAListOfReviewsForTheCourse | @Then | Validates that the user can see a list of reviews for the course, indicating successful navigation and data retrieval. |
| theSystemShouldIncrementTheUpvoteCount | @Then | Checks if the system has correctly incremented the upvote count for a review after the user selects to upvote it. |
| theSystemShouldDecrementTheUpvoteCount | @Then | Verifies if the system correctly decrements the upvote count for a review when the user removes their upvote. |
| theSystemShouldIncrementTheDownvoteCount | @Then | Ensures the system has appropriately incremented the downvote count for a review after the user selects to downvote it. |
| theSystemShouldDecrementTheDownvoteCount | @Then | Checks if the system properly decrements the downvote count for a review when the user removes their downvote. |
| theUserShouldSeeAMessageForNoReviews | @Then | Confirms that the user receives a message indicating there are no reviews for the course, useful in scenarios where no reviews are present. |

Each method in this class corresponds to a specific step in a Cucumber feature file, forming part of the overall behavior-driven development process for testing review viewing and interaction functionalities.

## Test Results

![image](https://github.com/Emilien-T/CourseChamp/assets/125670903/80579a13-aeae-4d60-b6ce-df652783b6d3)

In CourseChamp's current development phase, we're embracing a test-driven development (TDD) approach, which has predictably led to a phase where numerous tests are failing at the assertion stage. This is a deliberate aspect of our process. Our tests are crafted to predict the final, accurate outcomes, even though the actual functionalities of the system are still in the works. These assertion failures are not signs of problems but rather an integral part of the TDD methodology. They act as indicators for our development team to either implement new features or refine existing ones. As the development progresses and system components are built out, we expect these tests to start passing incrementally, eventually aligning with our initial expectations. This stage of failing tests, is an essential and planned aspect of our journey. As evidenced by the linked image which shows the tests successfully building and failing precisely where expected – at the assertion stage.


