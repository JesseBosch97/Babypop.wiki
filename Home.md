Welcome to the Babypop wiki!

To help students perform baby CPR during a practise session or an examination we made an application that gives real-time audio feedback on the different CPR actions.

First we created a computer program that will play text-to-speech generated sound files that are downloaded from the internet. Then we connected devices like a ventilation volume sensor. Finally we wrote algorithms to evaluate the input and give appropriate voice feedback.

So far, the four actions of CPR to be evaluated are:
-	Chest compressions (feedback on bpm and depth)
-	Ventilations (feedback on volume and time of ventilation)
-	Finger position over heart 
-	Head position 

Beware, the evaluation of the head position has not been implemented in the software yet. 

These actions are individually selectable to focus on one or more areas of the CPR. The allowed error on wrongful actions can be scaled to find the optimum trade-off between too much feedback and not enough.
Too much feedback can annoy more than help the student. Not enough feedback is dangerous as it can cause the students to learn the wrong technique and then applying that to a real baby. 

The voices themselves are configurable between male and female. At the moment, text-to-speech samples are used. When a definitive word list is compiled after testing with students, real voices can be recorded.

The baby weight is configurable as well. This is used in the ventilation evaluation.​ The correct air volume in a ventilation is 6-8 ml per kg of body weight.

# GUI
![scherm](https://user-images.githubusercontent.com/78701533/174582927-f08388a8-c368-41df-8feb-991ef971c41e.PNG)

The image above shows the GUI of the Baby Patient Simulator application. 
It has buttons for all the aforementioned functionality. Additionally, it has a big round button to simulate compressions. This button was initially created for testing purposes. It can quickly show if the whole system is working. As of yet, there has been no reason to remove it.

# Software diagrams
Most of these diagrams were created with plantuml. The source code for plantuml can be found at LINK HERE, should you wish the make changes and regenerate the diagram.

## Use Case diagram
![feedback-usecase](https://user-images.githubusercontent.com/78701533/174582156-87478629-ba98-47d5-8593-f5633b0b699a.png)

To provide medical students with automatic and real-time feedback on their CPR performance on the BabyPatientSimulator a system must be designed with the functionality displayed in the Use Case diagram above.

The Use Case diagram shows the actors that interact with the FeedbackDevice. They are represented by the people symbols outside the square. The Use Cases are a specific functionality connected to an actor. They are represented by ovals inside the box.

There are two primary actors on the left and one secondary actor on the right. They have the following roles:

* The Instructor configures the FeedbackDevice for the CPR session and connects to the BabyPatientSimulator.
* The Student performs CPR on the BabyPatientSimulator and receives feedback from the FeedbackDevice.
* The BabyPatientSimulator sends the data from its sensors to the FeedbackDevice.

## Sequence diagram
![sequence](https://user-images.githubusercontent.com/78701533/175017840-d5949d76-99dd-4494-98c1-5ee048d0c46b.png)

The following five software components are needed to achieve the functionality of the previous use case diagram.
* GUI: This will allow the instructor to press buttons to configure feedback and select voices.
* RequestModel: When the instructor presses a button on the GUI, this will send the requests to the appropriate classes.
* SerialPort: This will receive new serial data from a connected device.
* SerialData: This will convert the string of serial data to CPR data objects with individual values.
* FeedbackInteractor: This will evaluate the individual values and send the appropriate feedbackType to the AudioPlayer.
* AudioPlayer: This will use the received feedBackType to create the corresponding sound URL to find the soundfile and play the sound.


## Dependency tree
![file-structure](https://user-images.githubusercontent.com/78701533/174452937-21980723-5504-4eec-97a9-c34f9ea2919d.png)

The image above shows all the different software components in the system and how they depend on each-other.

The five branches are the main modules of the system across which the information flows from input (serial data or GUI) to the output (audio player).

The green boxes represent real implemented classes.
The blue boxes represent abstract interfaces. These can be seen as "blueprints" of desired behaviours that are inherited or implemented by its implementation class ending with "Impl".
The red box represents just a plain cpp file with generic functions.

The real classes at the top of each of the five branches communicate with each-other only through abstract classes(or interfaces). This decouples each branch from the others and they do not know (or care) about the other branches except for a few virtual functions in the interfaces. One of the advantages is that this makes the components individually testable.

The cprTypes file has been omitted for clarity because this class is used by virtually all other classes as the main method of interclass communication.


## Data input
![input](https://user-images.githubusercontent.com/78701533/174580231-b2bd0d85-dc1f-4c6e-8ef8-463b7c1963e8.png)

The program expects to receive new serial data in the following format:
* A header that describes the source of the data.
* A data value.
* A separation character.
* Another data value. Etc...

If desired, the header and separation characters can be changed simply by changing the appropriate strings in the CprTypes file.



### evaluateCompression
![evaluate-compression](https://user-images.githubusercontent.com/78701533/175031388-3f15affd-899c-4a36-9e0f-5659fa3a671c.png)

After serial data string has been converted to a specific CPR object with individual values, the evaluation takes place. First, the difference between the actual value and the desired value is stored in an accumulatedError variable. The evaluateCompression() function checks if the accumulated error has crossed a certain threshold, and returns the appropriate feedbackType. 
















## Class diagrams
The software has the following classes:

### CprTypes.cpp
![cpr-types](https://user-images.githubusercontent.com/78701533/174453114-f280b486-7729-4067-b05c-c7b1972e0d02.png)

### SerialDataImpl.cpp
![SerialData](https://user-images.githubusercontent.com/78701533/174453124-55f8857d-fe8e-433b-a396-d34e950a134e.png)

### FeedbackInteractorImpl.cpp
![FeedbackInteractor](https://user-images.githubusercontent.com/78701533/174453119-ed77a223-aad6-4cd1-bc64-87f6c87350de.png)

### CompressionFeedback.cpp
![CompressionFeedback](https://user-images.githubusercontent.com/78701533/174453128-6b05af9a-af48-4a45-bced-053c3b2860b3.png)

### VentilationFeedback.cpp
![VentilationFeedback](https://user-images.githubusercontent.com/78701533/174453127-cd9beadc-7ffc-4286-8446-2bf401b9d4af.png)



## Activity diagrams

### collectData
![collectData](https://user-images.githubusercontent.com/78701533/174453155-e399ae36-7572-4d7a-9130-841e0b5f5652.png)






