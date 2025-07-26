# Who is the owner of questions?
To document the decisions we made, we have decided to use a decision matrix and upload them to this page.

This is our matrix for deciding who is the owner of questions. We came to the conclusion that it should be the course. 
![Decision matrix for how questions relate to other entities](https://github.com/pkoerner/expert-parakeet/blob/main/doc/decision-matrix-questions.png)

# What is the procedure for corrections in the queue?
Procedure of corrections in the queue:
![Procedure of corrections in the queue](https://github.com/pkoerner/expert-parakeet/blob/main/doc/Ablauf Korrekturen in Queue.png)

# How to assign corrections?
This is our matrix for deciding how to assign corrections:
![Decision matrix for assigning corrections](https://github.com/pkoerner/expert-parakeet/blob/main/doc/decision-matrix-corrections.png)

# General information about the queue
On 07.07 we decided to implement a queue.

We also considered the following:

* We have all answers in the database.
* We need a new table “Assignments”. This contains the answer ID of the answer and the user ID of the corrector.
* We delete the “Corrector” from the ‘Corrections’ table, as we make the assignment via the “Assignments” table.
* The queue contains elements from the “Answers” table that are not in “Assignments”.
* There is only a queue for free text assignments.
