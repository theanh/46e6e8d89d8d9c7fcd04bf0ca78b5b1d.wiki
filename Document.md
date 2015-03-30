#Welcome to the App Survey wiki!

#General system model
* gem `rails-erd`
 - Run `bundle exec rake generate_erd` to regenerate (must have graphvis).
![ERD Model](https://raw.githubusercontent.com/theanh/46e6e8d89d8d9c7fcd04bf0ca78b5b1d/master/erd.png)
* Tables
 - `survey_surveys`, `survey_questions`, `survey_options`, `survey_attempts`, `survey_answers` were created by gem `survey`.
 - `user` is participants who respond to surveys.
* Why do I use this gem?
 - "If you are using Rails Admin or Active Admin, you can generate base CRUD screens for Survey" `- Runtime Revolution`
 - or "If you want a simple way to get started you can use the plain option which is a simple Rails scaffold to generate the controller and views related with survey logic" `- Runtime Revolution`

#General system logic
* User is a participant.
* Each time user attempt a survey, system register one attempt that has participant type is 'User'.
A attempt has series of answers for each question of a survey.
* At a top of each survey, user must register `name` and `email`, system will create new user if `email` was not exist!
* After finish a survey, system will show a result using a pie chart of the answers of the survey.

#General data flow
![General data flow](https://raw.githubusercontent.com/theanh/46e6e8d89d8d9c7fcd04bf0ca78b5b1d/master/data-flow.jpg)
* (link image: http://tech.blog.framgia.com/vn/?p=6647)

#Design structure and Coding standards
  1. Javascript
    + Variables
        - Global variables: begin with “$”
        - Class variables: begin with “_”
        - Local variables: don't use capital letter, only text, use “_” between separate words.
    + Function
        - Use capital letter at the beginning of each separate words beside the first one is in lower case.
    + Class
        - Use capital letter at the beginning of each separate words.
  2. Ruby
    + Currently I don't set common coding style for ruby. But next version, I would like to set ruby coding style according to these rules: https://github.com/styleguide/ruby

#Validation
* Common submit validating by Directive `valid-submit` auto watch submit form event valid or not.
* Custom validating watch block element valid or not.