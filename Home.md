# Assignment
Create a system that will register borrowed machines to customers. This system should allow the user to enter records of borrowed machines, as well as information about the latest revision of the machine and information about the customers who borrowed the machine. Each loan must include the date of the loan, the machine that was borrowed, its loan period, and the customer who borrowed the particular machine. In addition to basic information about the Customers entity, it will include an enum informing whether it is a legal entity or a natural person, and the Revision and Loan entities must have a date.

# Team Members
* Peter Baltazarovič
* Norbert Dopjera
* Lukáš Krekáň
* Márius Molčány

# Project
This project is developed with following tools:  
_**[Java 11](https://openjdk.java.net/projects/jdk/11/)**_  - as project language.  
_**[Maven](https://maven.apache.org/)**_  - for project management and build automation.  
_**[Spring Boot](https://spring.io/projects/spring-boot)**_ - as application framework.  

To build and test the project you can use Maven from command line with command _mvn clean install_. When project build is finished you can find _mr-launcher.jar_ file under build (or target) folder, containing all needed dependencies thanks to used _**[Spring Boot Maven plugin](https://docs.spring.io/spring-boot/docs/current/reference/html/build-tool-plugins.html)**_.  
_**[IntelliJ IDEA](https://www.jetbrains.com/idea/)**_ is able to import Maven projects and supports Spring Boot. Inside run/debug configurations add new Spring Boot configuration and specify _**cz.muni.fi.pa165.dmbk.machinerental.ApplicationLauncher**_ as the Main class. Project can be then build, tested and run from this IDE.

We also use _**[Lombok](https://projectlombok.org/)**_ library for code reduction and better maintenance. For example _**@Data**_ annotation over class will generate getters, setters, toString, equals, hashCode and constructors methods.

Running application also provides web interface for in-memory database. You can access it at [http://localhost:8080/h2-console](http://localhost:8080/h2-console). This is only used for development to check that database mappings are creating correctly and will be removed for production.

# Use Case diagram
![Use Case Diagram](https://i.imgur.com/j9capCy.png)
# Class diagram
![Class Diagram](https://i.imgur.com/bP5QBUo.png)
