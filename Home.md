# Evidence of testing

## Start_Diagnosis. funtion that initiates the system.
![image](https://github.com/user-attachments/assets/6aa42760-ba8b-4775-aeb0-eeaf3508349c)
***
It's function is to present the user with the purpose of the app, and show them how ot interact with it
***

## Input of Exact symptoms and output
![image](https://github.com/user-attachments/assets/6cffe059-1e76-4978-813d-15509668cc71)
***
In this example a pair of symptoms that are an exact match for a known issue have been input and as a result, the system is able to provide an exact diagnosis, describing the problem and advising the user on what actions to take.
***

## Input of partial symptoms and output
![image](https://github.com/user-attachments/assets/e8fdc064-27d2-4990-aee2-69144df303ec)
***
In this situation, the user has input partial symptoms as they are not able to identify any more than the one they already have.
On inputting this symptom, the system is then able to provide several potential diagnoses based on the symptoms it has stored in its database and it provides a score that shows how many potential diagnoses match the symptoms provided, with the score indicating the number of symptoms provided that match potential diagnoses. i.e. a score one one shows that one symptom matches one of the symptoms in the potential diagnosis while a score of two indicates two matching symptoms annd so on. The higher the score, the higher the diagnosis will place in the list indicating that there is a higher likelihhood of the potential diagnosis being the most likely candidate of the actual diagnosis.
***