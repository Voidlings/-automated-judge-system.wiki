# Design

# Class Diagram

# Design Patterns used:


 ## Composite Design Pattern
 * Purpose: The composite design pattern was used to treat the Folder and JavaFile classes uniformly. They both implemented the FileComponent interface, this interface contains four abstract methods, getname, setName, isFolder, and getPath. This Design Pattern was implemented in a attempt to compose objects of similar nature into a hierachal system and then use them as though they were indiviual/ ungrouped components.
  
## Strategy Design Pattern:
 * Purpose: The Strategy Design Pattern was used to give the system options in relation to file conversion.The two strategies for conversion would be the implementation of the two concrete strategy classes JavatoText and PDFtoTexT, both these classes implement the FileConverter interface. The implementation of this code can be seen in the JavaHandler class and the SpecificationHandler class.


## Conformance to SOLID:
* # Single Responsibility Principle:
 * Each class is designed with a single responsibility.
  Examples: The ZIPFileHandler class is solely responsible for the extracting of composite objects referred to as files or folders from a compressed version of a folder.


 * # Open/Closed Principle:
 In the applications implementation Open/ Closed principle was used in multiple instance in an attempt to design Classes and Methods to facilitate new functionality without editing existing source code. This was done through the use of interfaces that allow the implemented concrete classes to facility modified functionality. seen in the
 * # Liskov Substitution Principle:
All SubTypes are replaceable by the their base classes. For Example Specification Components can make reference to all of the functionalities of its subtype specification class.


 * # Interface Segregation Principle:
 Class within the application a not forced to implement interfaces in which is not 100% necessary for the functionality of the concrete class.
 * # Dependency Inversion Principle:
 Concrete Classes that implement a high level module (Abstract Classes, Interfaces, etc) are not directly instantiated with there static and dynamic types being that of the low level class. Polymorphism is used throughout the application where the static type is that of the high level module and the dynamic type is that of the low level module for all possible instances of Instantions and object references. 

