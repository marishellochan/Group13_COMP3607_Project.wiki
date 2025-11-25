## Design Patterns in our Application!

## Patterns Implemented

### 1) The Singleton Pattern
Use: Game.java, PlayerTurnManager.java, GameData.java, EventLogger.java

Basis: This pattern supports one instance variable of core classes to be utilized throughout the game

### 2) The State Pattern
Use: GameState.java hierarchy:- BeginningState, PlayState, EndState

Basis: This maintains better flow via different states, which evades inaccurate operations in unconventional states

### 3) The Template Pattern
Use: TemplateLoadData.java with concrete class implementations for the CSV, JSON, XML

Basis: This creates a skeletal format for general file parsing, whilst allowing variations for the unique implementations of file type

### 4) The Observer Pattern
Use: Subject.java, Observer.java interfaces with EventLogger

Basis: This attempts to decouple our event logging from the logic of gameplay, to enable automatic process mining

### 5) The Strategy Pattern 
Use: ReportGenerator.java interface with specific format implementations

Basis: This allows the report generation in various formats such as the TXT, DOCX, PDF without changing the core operations