Welcome to the Babypop wiki!

# Software diagrams
These diagrams were created with plantuml. The source code for plantuml can be found at LINK HERE, should you wish the make changes and regenerate the diagram.

## Use Case diagram
To provide medical students with automatic and real-time feedback on their CPR performance on the BabyPatientSimulator a system must be designed with the functionality displayed in the Use Case diagram below.

The Use Case diagram shows the actors that interact with the RealtimeFeedbackDevice. They are represented by the people symbols outside the square. The Use Cases are a specific functionality connected to an actor. They are represented by ovals inside the box.

There are two primary actors on the left and one secondary actor on the right. They have the following roles:

* The Instructor configures the RealTimeFeedbackDevice for the CPR session, connects to the BabyPatientSimulator and monitors the students CPR performance.
* he Student performs CPR on the BabyPatientSimulator and receives feedback from the RealTimeFeedbackDevice.
* The BabyPatientSimulator sends the data from its sensors to the RealtimeFeedbackDevice.

![feedback-usecase](https://user-images.githubusercontent.com/78701533/174494928-b46fae64-87fb-4bec-b2fe-a64f62fd4a30.png)




## Sequence diagram
![sequence](https://user-images.githubusercontent.com/78701533/174453043-2b4ca003-057d-489b-bd79-406fa2b8d942.png)

## Dependency tree
![file-structure](https://user-images.githubusercontent.com/78701533/174452937-21980723-5504-4eec-97a9-c34f9ea2919d.png)

The image above shows all the different software components in the system and how they depend on each-other.

The five branches are the main modules of the system across which the information flows from input (serial data or GUI) to the output (audio player).

The green boxes represent real implemented classes.
The blue boxes represent abstract interfaces. These can be seen as "blueprints" of desired behaviours that are inherited or implemented by its implementation class ending with "Impl".
The red box represents just a plain cpp file with generic functions.

The real classes at the top of each of the five branches communicate with each-other only through abstract classes(or interfaces). This makes each branch independent of the implementation detail of another branch. In other words, each branch does not know (or care) about the other branches except for a few virtual functions in the interfaces.

The SerialPortImpl class implements the SerialPort functionality and sends newly received data to the SerialData interface. 

The SerialDataImpl class implements the SerialData functionality and talks to the FeedbackInteractor.

The RequestModel holds the functionality that the user request by interacting with the GUI. 

The cprTypes component has been omitted for clarity because this class is used by virtually all other classes as the main method of interclass communication.



## Class diagrams
The software has the following classes:

### CprTypes
![cpr-types](https://user-images.githubusercontent.com/78701533/174453114-f280b486-7729-4067-b05c-c7b1972e0d02.png)

### FeedbackInteractor
![FeedbackInteractor](https://user-images.githubusercontent.com/78701533/174453119-ed77a223-aad6-4cd1-bc64-87f6c87350de.png)

### CompressionFeedback
![CompressionFeedback](https://user-images.githubusercontent.com/78701533/174453128-6b05af9a-af48-4a45-bced-053c3b2860b3.png)

### VentilationFeedback
![VentilationFeedback](https://user-images.githubusercontent.com/78701533/174453127-cd9beadc-7ffc-4286-8446-2bf401b9d4af.png)

### SerialData
![SerialData](https://user-images.githubusercontent.com/78701533/174453124-55f8857d-fe8e-433b-a396-d34e950a134e.png)

## Activity diagrams
The following algorithms do most of the work:
### collectData
![collectData](https://user-images.githubusercontent.com/78701533/174453155-e399ae36-7572-4d7a-9130-841e0b5f5652.png)


### evaluateCompression
![evaluate-compression](https://user-images.githubusercontent.com/78701533/174453160-5c3b0804-f58f-4d32-b94e-7fa3ac95fa1c.png)



