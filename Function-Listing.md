[Back to homepage](https://github.com/kkCoder111/quizmaster/wiki)

# Quizmaster - Function Listing

**setQuizName**(_name (str), creator(str)_):
Sets the displayed name and author of the quiz.

For example, if you add `setQuizName("My Quiz", "kkCoder111")` to your program, the console will print `Quiz: My Quiz by kkCoder111` instead of `Quiz: Untitled Quiz by [current username]`.

**default_point_values**(_point_value_ (int)):

Sets the default point values for questions.

If this function is not run or _point_value_ is set to a value less than 0, the default point values will default to 500.

**add_question**(_question_title (str), answer_list (list), correct_answer (str), point_value (int)_):

Sets the question title, list of answers, the correct answer, and the point value for the question.

If the _point_value_ is set to a value less than 0, the default point value will be used.


**startQuiz**()

Starts the quiz.