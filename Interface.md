| root | url | method | function | payload | auth | return |
|------|-----|--------|----------|---------|------|--------|
| /login | /teacher| post | login for course teacher user| {username, password} | | redirect |
| | /learner| post | login for course learner user | {username, password} | | redirect |
| | /superuser | post | login for superuser | {username, password} | | redirect |
| /register | /teacher| post | register for teacher user | {username, password, email, university, gender, userinfo } | | {success,message} |
| | /learner| post | register for learner user | {username, password, email, location, gender, userinfo} | | {success, message} |
| /course| /all | get | get all courses| - | | {total, course:[Course]} |
| | /:id | get | get course with specified id | - | | Course|
| | /:id/enrolledLearner | get | get public profile of enrolled learners| - | T | {total, learner:[Learner]}|
| | /:id/progress| get | get course progress list| - | T | {total, progress:[Progress]} |
| | /:id/discussion| get | get discussion list of a course| - | | {total, discussion:[Discussion]} |
| | /latest | get | get latest course with number <total> | total | | {total, course:[Course]} |
| | /publish | post | publish a course| {Course} | T | {success, message} |
| /learner| /profile| get | get user private profile | - | T | learner|
| | /profile/edit | post | modify user profile | {key, value} | T | {success, message} |
| | /course/watched | get | get all watched courseof current user | - | T | {total, course:[Course]} |
| | /course/joined | get | get all joined course of current user | - | T | {total, course:[Course]} |
| | /course/join/:courseId | post | join a course for current user | - | T | {success, message} |
| | /course/unjoin/:courseId | post | unjoin a course for current user | - | T | {success, message} |
| | /course/watch/:courseId | post | watch a course for current user | - | T | {success, message} |
| | /course/unwatch/:courseId | post | unwatch a course for current user | - | T | {success, message} |
| | /:courseId/learn/outline| get| get a course learning outline(including learning material) for current user | - | T | {total, course:[Course]} |
| | /:courseId/learn/:progressID/quiz| post| post a quiz form for specific course progress| - | T | {total, quiz:[Quiz],quizScore} |
| | /:courseId/learn/:progressID/discussion| post | publish a new discussion for a specific progress | discussion| T | {success, message} |
| | /discussion/all</del> | get | get all discussion of current user | - | T | {total, comment:[Comment]} |
| /teacher| /course| get | get all taught course for current user | - | T | {total, course:[Course]} |
| | /progress/add | post | add a progress for a course| {courseID, material, quiz, desc} | T | {success, message} |
| | /:courseID/view| get | get all learners info for a course| {courseID} | T | {total, learner:[ Learner], ratio} |
| | /examDiscussion| post| examing an discussion| {discussionID, approve, remark} | T | {success, message} |
| /superuser |/allCourse | get | get available or unavailble course| - | T | {total, course:[Course]} |
| |/allDiscussion | get | get available or unavailble discussion| - | T | {total, discussion:[Discussion]} |
| |/examCourse | post | examine a course| {courseID, approve, remark} | T | {success, c} |

for Course and Discussion pls see database schema.

for all interfaces with auth==T, will redirect to login page if fail the auth.
***
