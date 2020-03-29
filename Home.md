# Zadanie
Vytvořte systém, který bude evidovat vypůjčené stroje zákazníkům. Tento systém by měl umožnit uživateli zadávat záznamy o vypůjčených strojích, dále informace o poslední revizi stroje a informace o zákaznicích, kteří si stroj vypůjčili. V každé výpůjčce musí být evidován datum vypůjčení, stroj, který byl vypůjčen, jeho doba vypůjčení a zákazník, který si konkrétní stroj půjčil. Kromě základních informací o entitě Zákazníci, bude obsahovat enum informující, zda se jedná o právnickou či fyzickou osobu, v entitách Revize a Výpůjčka musí být datum.

# Členovia tímu
* Peter Baltazarovič
* Norbert Dopjera
* Lukáš Krekáň
* Márius Molčány

# Projekt
This project is developed with following tools:  
_**[Java 11](https://openjdk.java.net/projects/jdk/11/)**_  - as project language.  
_**[Maven](https://maven.apache.org/)**_  - for project management and build automation.  
_**[Spring Boot](https://spring.io/projects/spring-boot)**_ - as application framework.  

To build the project you can use Maven from command line with command _mvn clean install_. When project build is finished you can find _mr-launcher.jar_ file under build (or target) folder, containing all needed dependencies thanks to used _**[Spring Boot Maven plugin](https://docs.spring.io/spring-boot/docs/current/reference/html/build-tool-plugins.html)**_.  
_**[IntelliJ IDEA](https://www.jetbrains.com/idea/)**_ is able to import Maven projects and supports Spring Boot. Inside run/debug configurations add new Spring Boot configuration and specify _**cz.muni.fi.pa165.dmbk.machinerental.ApplicationLauncher**_ as the Main class. Project can be then build and run from this IDE.
