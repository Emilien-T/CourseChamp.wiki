# View Reviews

## Overview
**User Story**
* US001: As a user of CourseChamp, I would like to be able to view the reviews left by users on a certain course page so that I can assess a course based on other's impressions.

| Task   | Estimated Effort | Effort | Developer |
|--------|------------------|--------|-----------|
|Frontend| 2 | 2 | Emilien |
|Backend | 3 | 3 | Marc |
|Testing | 2 | 2 | Bilar |

## Backend
### View Review Service Methods
| Method         | Description | Input Parameters | Output | Exception Handling |
|--------------|---------------------|---------------|--------|-----------------| 
|`verifyReview()` | Finds a review | int id, int rating, String text | Returns review | "Review not found or rating and text don't match" |

## Testing
### Review Service Tests 
| Test                                      | Description                                               |
|-------------------------------------------|-----------------------------------------------------------|
| `testFindReviewsByCourseCodeSuccess`      | Tests successful retrieval of reviews by course code.     |
| `testFindReviewsByCourseCodeNotFound`     | Tests handling when no reviews are found for a course code. |
| `testFindReviewsByCourseCodeNullCourseCode` | Tests handling of null course code input.                |
| `testFindReviewsByCourseCodeEmptyCourseCode` | Tests handling of empty course code input.             |
| `testGetReview`                           | Tests successful retrieval of a review by ID.             |
| `testGetReviewNotFound`                   | Tests handling when a review is not found by ID.          |
| `testFindReviewsByCourseCodeNull`         | Tests handling of null input in findReviewsByCourseCode.  |



## Frontend
* Insert image

Description

# Create Reviews

## Overview
**User Story**
* US0017: As a user with a CourseChamp account, I would like to create a review, so that I can describe my experience with a course.

| Task   | Estimated Effort | Effort | Developer |
|--------|------------------|--------|-----------|
|Frontend| 2 | 2 | Walid |
|Backend | 3 | 3 | Sofia |
|Testing | 2 | 2 | Adam |

## Backend
### Create Review Service Methods
| Method         | Description | Input Parameters | Output | Exception Handling |
|--------------|---------------------|---------------|--------|-----------------|
|`createReview()`| Service method to store a created review in the database | 'Review review' | Saves review in the repository | Throws HttpStatus.NOT_FOUND, "A review with this Id already exists" if a review with the same Id already exists. |
|`getReviewById()` |Service method to fetch an existing review with a specific ID from the database | int reviewId | returns review corresponding to Id | Throws HttpStatus.NOT_FOUND, "Review not found" if a review does not exist.|
|`findReviewsByCourseCode()` | Service method to fetch reviews in the database for a specific course code. | String courseCode | List of ReviewResponseDto containing review data | Throws HttpStatus.NOT_FOUND, "No reviews found for this course." if a review does not exist, throws HttpStatus.BAD_REQUEST "Course code cannot be null or empty" if courseCode is empty. |

## Testing
### Create Review Service Tests 
| Test                                      | Description                                               |
|-------------------------------------------|-----------------------------------------------------------|
| `testCreateReview`                        | Tests successful creation of a review.                    |
| `testCreateReviewNull`                    | Tests handling of null review input in creation.          |
| `testCreateReviewNullCourseOffering`      | Tests handling of review creation with null course offering. |
| `testCreateReviewNullText`                | Tests handling of review creation with null text.         |
| `testCreateReviewNullRating`              | Tests handling of review creation with null rating.       |


## Frontend
* Insert image

Description