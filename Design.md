# Design

# Class Diagram
Link: [Class Diagram Image for Visibility](https://i.imgur.com/cim0K1X.jpeg)
[![OPP Class Diagram](https://i.imgur.com/cim0K1X.jpeg)](https://i.imgur.com/cim0K1X.jpeg)

# Design Patterns used:


 ## Composite Design Pattern
 * Purpose: The composite design pattern was used in the FileHandling phase of the system. It comprises of the classes Folder, JavaFile, FileComponent and ZIPFileHandler. The FileComponent interface works as the "Component" in the design pattern and contains four abstract methods, getname, setName, isFolder, and getPath. The Folder and JavaFile classes both implemented the FileComponent interface, with JavaFile as the leaf, and Folder as the Composite in the pattern as it may contain other Folders (subfolder) or JavaFiles. This Design Pattern was implemented to provide a uniform hierarchical structure so that the file components can be treated uniformly without concern to whether they are simple (Leaf) or complex (Composite) structures .
  
 ## Strategy Design Pattern:
 * Purpose: The Strategy Design Pattern was used to give the system options in relation to file conversion for the Specification Handling phase. The FileConverter interface is the Strategy Interface of the pattern and the two concrete strategy classes, JavatoText and PDFtoTexT, both implement the FileConverter interface. The implementation of this code can be seen in the JavaHandler class and the SpecificationHandler class. It enhances the flexibility of the system as the appropriate strategy for converting the files can be chosen as necessary.

 ## Template Design Pattern:
 * Purpose: The Template Design Pattern was used for the test cases. It involves the TestCase interface and two concrete classes that implement it; the AttributeTestCase and MethodTestCase classes. The pattern allows for a common structure to be defined for the tests as seen in the TestCase interface with two methods performTests and getTotalScore. Each concrete class implements these methods in their own way for the methods and attributes ensuring a consistent testing behavior in the system. This pattern also enhances code reusability by defining the skeleton algorithm for the Test Case methods so that duplicate code is reduced across the various Test Cases.


***

# Conformance to SOLID:
 ## Single Responsibility Principle:
 * Each class is designed with a single responsibility.
  Examples: The ZIPFileHandler class is solely responsible for the extracting of composite objects referred to as files or folders from a compressed ZIP folder.


 ## Open/Closed Principle:
 In the implementation, Open/ Closed principle was used in multiple instance in an attempt to design Classes and Methods to facilitate new functionality without editing existing source code. This was done through the use of interfaces that allow the implemented concrete classes to facilitate modified functionality. For instance, this is seen with the ZIPFileHandler class and FileHandler interface. The ZIPFileHandler implements this interface to work with .zip files and the presence of the FileHandler interface allows for future extensions where the system may be extended to work with files other than ZIPs.

 ## Liskov's Substitution Principle:
All subtypes are replaceable by the their base classes. For Example Specification Components can make reference to all of the functionalities of its subtype specification class.


 ## Interface Segregation Principle:
 Class within the application are not forced to implement interfaces in which is not 100% necessary for the functionality of the concrete class. This is seen with the interfaces such as FileHandler (in FileHandling), Generator (in ReportHandling), FileConverter (in SpecificationHandling) and TestCase.

 ## Dependency Inversion Principle:
 Concrete Classes that implement a high level module (Abstract Classes, Interfaces, etc.) are not directly instantiated with their static and dynamic types being that of the low level class. Polymorphism is used throughout the application where the static type is that of the high level module and the dynamic type is that of the low level module for all possible instances of Instantiations and object references. 

