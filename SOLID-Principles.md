## What SOLID principles were used?

### S- Single Responsibility Principle
* Each file parser operates only on its specific format
* EventLogger.java: Handles event logging only
* GameHistory.java: Only deals with the turn history for reports
* Turn.java: Data only for turn information


### O- Open/Closed Principle
* GameState.java hierarchy allows adding new game states without changing the already existing states


### L- Liskov Substitution Principle
* Every file parser class implements the 'TemplateLoadData' interface
* All GameStae subclasses could be substituted with their parent without breaking the game functionality


### I- Interface Segregation Principle
* There are basic and focused interfaces such as Subject.java and Observer.java
* ReportGenerator.java consists a single method for the report generation


### D- Dependency Inversion Principle
* Game.java depends on the GameState abstraction and not on a concrete state implementation
* Report generation depends on the ReportGenerator interface, and not on concrete formatters

