#Welcome to the App Survey wiki!

#General system model
    + Run `bundle exec rake generate_erd` to regenerate (must have graphvis).
      ![ERD Model](https://raw.githubusercontent.com/theanh/46e6e8d89d8d9c7fcd04bf0ca78b5b1d/master/erd.png)
    + Tables `survey_surveys`, `survey_questions`, `survey_options`, `survey_attempts`, `survey_answers` were created by `gem survey`
    + User is a participant.
    + Each time user attempt a survey, system register one attempt that has participant type is 'User'.
A attempt has series of answers for each question of a survey.

#Design structure and Coding standards
  1. Javascript
    + Variables
        - Global variables: begin with “$”
        - Class variables: begin with “_”
        - Local variables: don't use capital letter, only text, use “_” between separate words.
    + Function
        - Use capital letter at the beginning of each separate words beside the first one is in lower case.
Class
        - Use capital letter at the beginning of each separate words.
  2. Ruby
    + Currently I don't set common coding style for ruby. But next version, I would like to set ruby coding style according to these rules: https://github.com/styleguide/ruby