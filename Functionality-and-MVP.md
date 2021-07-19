### 1. Splash/Landing page and User Auth
+ Instructors and students can log in from the splash page
+ Only students can sign up for new accounts
+ Instructor accounts can only be created by an admin
+ Users can log in as a demo instructor and as a demo student
+ Errors are rendered upon invalid entries
+ All users must be signed in to interact with the application

### 2. Questions CRUD
+ Students can create and post a question
+ Students can view all questions
+ Students can only update or delete their own questions
+ Instructors can view all questions and be assigned, they will be the main contact for resolving the question
+ Users can select different tabs to view:
  * all resolved questions
  * all pending questions
  * all questions relating to the user
  + most upvoted questions
+ Once the student's issue is resolved, the assigned instructor or the student can close the question
+ Any student can take a resolved question and repost as a new question of their own

### 3. Answers CRUD
+ Students can create and post comments
+ Students can view all comments
+ Students can only update or delete their own comments
+ Instructors can create and post answers
+ Instructors can view all answers
+ Instructors can only update or delete their own answers
+ the final answer gets pinned below the question as the first comment
+ once a question has been closed, users are no longer able to post comments

### 4. Search
+ Users can search past questions/answers by keywords

### 5. Upvoting
+ Users can upvote a question
+ The most upvoted questions can be viewed in the "Top Questions" tab
+ Users can view all their upvoted questions

### BONUS
+ Tags/Categories
+ Users by groups
+ Add admin user who can create TA/instructor accounts
