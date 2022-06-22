Welcome to the Babypop wiki!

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





## User input 
![scherm](https://user-images.githubusercontent.com/78701533/174582927-f08388a8-c368-41df-8feb-991ef971c41e.PNG)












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



