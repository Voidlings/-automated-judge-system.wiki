# Implementation
- **How to Run:**
  - To run the project, follow these steps:
    1. Choose and install a Java IDE (e.g., IntelliJ IDEA, Eclipse, or Visual Studio Code).
    2. Install Java Development Kit (JDK).
    3. Download and set up the Spire.PDF library.
    4. Clone or download the project code from the GitHub repository.
    5. Obtain a valid license key for the Spire.PDF library.
    6. Configure the project by updating the license key in the code.
    7. Refer to the ZIPFile requirements below before proceeding.
    8. * If you are using a downloaded IDE:
           * Ensure the workspace has access to your File System
           * On the `App` class replace the  value in the `directoryPath` variable with the path to your ZIP file located on your device.
       * If you are using an online platform such as Github Codespaces:
           * Upload the ZIP file to the same directory as the `App.java` file.
           * On the `App` class replace the  value in the `directoryPath` variable with the name of your ZIP file `eg. StudentSubmissions.zip`.
    9. Run the `App` class with the main method.

- **Setup Requirements:**
  - The setup requires JDK, an IDE, the Spire.PDF library, and a valid license key. Additional instructions may be found in the project documentation.

- **ZIP File Requirements:**
  - The system accepts the following hierarchy for the zip File:  
  ![Zip Hierarchy](https://i.imgur.com/DOmfKqy.png)  
  - Note: **Each** submission folder on the zip file should include java files and the rubric in **PDF** format for accurate evaluation.


# Testing and Evaluation
- **Test Cases and Suites:**
  - The project employs test cases for grading attributes (`AttributeTestCase`) and methods (`MethodTestCase`). These cases evaluate Java files against specifications, producing attribute and method evaluations.


* The attrTestcase method conducts attribute testing by analyzing each item in the SpecificationComponents within the specs and javaFiles. If a class name from javaFiles matches one in specs, the method then examines all attributes in the corresponding Java file. For every attribute encountered, the method creates a new AttributeEval object, removes any spaces, and disregards "private," "public," or "static" modifiers. The newly created object is then added to the attributeEvals list, and the totalScore is incremented. Even without an attribute, an AttributeEval object is generated without affecting the score.


* The methodTestCase method is responsible for executing method test cases. It iterates through each SpecificationComponents item in both specs and javaFiles. If a class name in javaFiles includes a class name present in specs, the method proceeds to iterate over all the methods within the corresponding Java file. Upon identifying the existence of a method (after space removal), it generates a new MethodEval object with the method, includes it in methodEvals, and increases the totalScore. In the event that the method is not found, the method still generates a new MethodEval object without affecting the score.


- **Demo Video Link:**
[Video Link](https://www.youtube.com/watch?v=rP4U4X1dG0g)