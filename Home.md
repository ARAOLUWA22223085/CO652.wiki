# Evidence of testing

## Run_Diagnosis. funtion that initiates the system.
![image](https://github.com/user-attachments/assets/f99cde0c-9720-437d-a09b-d3e510187d26)
***
Its function is to present the user with the list of symptoms that are currently stored in the system that it is capable of diagnosing.
In order to improve this part of the system in future, the integration of NLP to just convert user input into simple terms capable of being interepreted by the system would be the next step as it would remove the need fpr a specified list of terms and rather allow for more easy communication between user and system making it far more accessible.
***

## Input of Exact symptoms and output
![image](https://github.com/user-attachments/assets/8d95de75-5a61-482f-b6ce-a22922762ffc)
***
In this example a pair of symptoms that are an exact match for a known issue have been input and as a result, the system is able to provide an exact diagnosis, describing the problem and advising the user on what actions to take.
***

## Input of partial symptoms and output
![image](https://github.com/user-attachments/assets/0c9f9336-3221-4b0d-91d0-ff3d14919d01)
***
In this situation, the user has input partial symptoms as they are not able to identify any more than the one they already have.
On inputting this symptom, the system is then able to provide several potential diagnoses based on the symptoms it has stored in its database and it provides a score that shows how many potential diagnoses match the symptoms provided, with the score indicating the number of symptoms provided that match potential diagnoses. i.e. a score one one shows that one symptom matches one of the symptoms in the potential diagnosis while a score of two indicates two matching symptoms annd so on. The higher the score, th ehigher the diagnosis will place in the list indicating that there is a higher likelihhood of the potential diagnosis being the most likely candidate fo the actual diagnosis.
***