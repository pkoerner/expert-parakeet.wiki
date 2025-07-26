To document the decisions we made, we have decided to use a decision matrix and upload them to this page.

This is our matrix for deciding who is the owner of questions. We came to the conclusion that it should be the course. 
![Decision matrix for how questions relate to other entities](https://github.com/pkoerner/expert-parakeet/blob/main/doc/decision-matrix-questions.png)

Ablauf der Korrekturen in der Queue (Process of corrections in the queue):
![Process of corrections in the queue](https://github.com/pkoerner/expert-parakeet/blob/main/doc/Ablauf Korrekturen in Queue.png)

Das ist unsere Decision-Matrix um die Zuweisung von Korrekturen festzulegen (This is our matrix for deciding how to assign corrections):
![Decision matrix for assigning corrections](https://github.com/pkoerner/expert-parakeet/blob/main/doc/decision-matrix-corrections.png)

Am 07.07 haben wir uns dazu entschieden eine Queue umzusetzen.

Außerdem haben wir uns folgendes überlegt:

Wir haben in der Datenbank alle Answers.
Wir brauchen eine neue Tabelle "Assignments". Diese enthält die Answer-Id der Answer und User-Id vom Korrektor.
Wir löschen den "Corrector" aus der Tabelle "Corrections", da wir die Zuweisung über die Tabelle "Assignments" machen.
Die Queue enthält Elemente aus der Tabelle "Answers", die nicht in "Assignments" sind.
Eine Queue gibt es nur für Freitextaufgaben.
/
On 07.07 we decided to implement a queue.

We also considered the following:

We have all answers in the database.
We need a new table “Assignments”. This contains the answer ID of the answer and the user ID of the corrector.
We delete the “Corrector” from the ‘Corrections’ table, as we make the assignment via the “Assignments” table.
The queue contains elements from the “Answers” table that are not in “Assignments”.
There is only a queue for free text assignments.

Translated with [DeepL.com](https://www.deepl.com/?utm_campaign=product&utm_source=web_translator&utm_medium=web&utm_content=copy_free_translation) (free version)