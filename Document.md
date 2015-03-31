#Welcome to the App Survey wiki!

#General system model
* gem `rails-erd`
 - Run `bundle exec rake generate_erd` to regenerate (must have graphvis).
![ERD Model](https://raw.githubusercontent.com/theanh/46e6e8d89d8d9c7fcd04bf0ca78b5b1d/master/doc_image/erd.png)
* Tables
 - `survey_surveys`, `survey_questions`, `survey_options`, `survey_attempts`, `survey_answers` were created by gem `survey`.
 - `user` is participant who responds to surveys.
* Why do I use this gem?
 - "If you are using Rails Admin or Active Admin, you can generate base CRUD screens for Survey" `- Runtime Revolution`
 - or "If you want a simple way to get started you can use the plain option which is a simple Rails scaffold to generate the controller and views related with survey logic" `- Runtime Revolution`

#General system logic
* User is a participant.
* Each time user attempts a survey, the system will register one `attempt` that has participant's type as 'User'.
An attempt has series of answers for each question of a survey.
* At a top of each survey, user must register `name` and `email`, the system will create a new `user` if `email` does not exist!
* After finishing a survey, the system will show a result using a pie chart of the answers of the survey.

#General data flow
![General data flow](https://raw.githubusercontent.com/theanh/46e6e8d89d8d9c7fcd04bf0ca78b5b1d/master/doc_image/data-flow.jpg)
* (link image: http://tech.blog.framgia.com/vn/?p=6647)

#Design Structures and Coding standards
  1. Javascript
    + Variables
        - Global variables: begin with “$”
        - Class variables: begin with “_”
        - Local variables: do not use capital letters, only text, use “_” between words.
    + Function
        - Except the first word in lower case, use capital letters at the beginning of next words.
    + Class
        - Use capital letters at the beginning of each word.
  2. Ruby
    + Currently I do not set common coding style for ruby. But in next version, I would like to set ruby coding style according to these rules: https://github.com/styleguide/ruby
  3. API Return value
    + Success `status` is `1`
    + Error `status`
      - `100` missing parameter
      - `101` invalid parameter
      - `102` no log in
      - `103` required operator permission
      - `104` object not found
      - `105` task finished unexpectedly

#Validation
* Submission in form validated by common directive `valid-submit` that auto watches that event whether is valid or not.
* Custom validation watches each block of elements whether is valid or not.
![Custom validation](https://raw.githubusercontent.com/theanh/46e6e8d89d8d9c7fcd04bf0ca78b5b1d/master/doc_image/block_validate.png)