

| Term                     | Definition                                                                                                               | More                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| user                     | An entity that is using some functionalities provided by expert-parakeet.                                                |                                                             |
| question                 | General question, which can be expressed in multiple ways, always containing a question statement.                       |                                                             |
| question-statement       | Text specifying the task/question a student has to fulfill/answer.                                                       |                                                             |
| question-set             | A collection of questions referred to as a "test" in the domain.                                                         |                                                             |
| free-text question       | A question that expects an answer in free-text form.                                                                     |                                                             |
| multiple-choice question | A question for which multiple possible-solutions can be chosen from a predefined selection of possible-solutions.        |                                                             |
| single-choice question   | A question for which only one possible-solution can be chosen from a predefined selection of possible-solutions.         |                                                             |
| drag-and-drop question   | A question for which answers have to be arranged in a certain way.                                                       | (Not implemented)                                           |
| answer                   | A selection/statement to a certain question provided by a student.                                                       |                                                             |
| answer-set               | A set of selections/statements corresponding to a question-set provided by the administrator.                            | (Not implemented)                                           |
| possible-solution        | A predefined option a user can choose as an answer. Possible-solutions are defined by the administrator.                 |                                                             |
| solution                 | The correct answer to a question defined by the administrator. (Should be one of the possible-solutions for a question.) | Not applicable to all question types.                       |
| point                    | A unit for quantifying the correctness of an answer provided by a student.                                               |                                                             |
| grading                  | A number of points given to an answer by a corrector or auto-grading.                                                    |                                                             |
| auto-grading             | A system that automatically grades a answer.                                                                             | Not applicable to all question types.                       |
| evaluation-criteria      | A set of specifications provided by the administrator to the correctors to provide grading guidelines.                   | Mostly used where auto-grading is not applicable.           |
| course                    | Refers to a university course. It has question-sets assigned to it.                                                       |                                                             |
| course-name               | Name referring to a specific course                                                                                       |                                                             |
| course-iteration                   | An iteration of a course in a certain semester.                                                                           |                                                             |
| student                  | A user that is allowed to answer question-sets from certain courses.                                                     |                                                             |
| corrector                | A user that is allowed to evaluate question-sets answered by students.                                                   |                                                             |
| correction               | A pair of a grading and a feedback given by a corrector to a certain answer.                                             |                                                             |
| correction-set           | A collection of corrections of which correspond to a answer-set provided by the student.                                 | Automatic back reference to question-set. (Not implemented) |
| administrator            | A user that is able to create and edit question-sets.                                                                    |                                                             |
| solution | A possible solution statement used for single-/multiple-choice questions. It also has an id.                                                                    |                                                             |

