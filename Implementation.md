# Implementation Guide!
## This contains: Instructions & File Format Details

### How to Run Jeopardy

### Requirements
* You would require Java 8 or later
* Maven would need to be installed
* Git is necessary for cloning the repository

### Steps
1. **Clone the repository:** ```bash   git clone https://github.com/marishellochan/Group13_COMP3607_Project.git

1. **Go to the project folder:** cd Group13_COMP3607_Project

1. **Compile/Run using Maven:**
* mvn clean compile
* mvn exec:java -Dexec.mainClass="com.group13.App"

### File Formats
**CSV Format:**    
        Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
    Science,100,What is H2O?,Oxygen,Water,Hydrogen,Gold,B



**JSON Format:**  

    [
     {
        "Category": "Science",
        "Value": 100,
        "Question": "What is H2O?",
        "Options": {
        "A": "Oxygen",
        "B": "Water", 
        "C": "Hydrogen",
        "D": "Gold"
        },
        "CorrectAnswer": "B"
     }
    ]


**XML Format:**

    <Questions>
    <QuestionItem>
        <Category>Science</Category>
        <Value>100</Value>
        <QuestionText>What is H2O?</QuestionText>
        <OptionA>Oxygen</OptionA>
        <OptionB>Water</OptionB>
        <OptionC>Hydrogen</OptionC>
        <OptionD>Gold</OptionD>
        <CorrectAnswer>B</CorrectAnswer>
    </QuestionItem>
    </Questions>


## Game Flow: How to Play
* Start the app and choose to load a game file (CSV, JSON, XML)
* Select the number of players
* Enter the name of each player
* Each player will take a turn choosing a category and a question value
* A question appears where the player must provide an answer
* The game judges if the answer is correct and updates the score
* The next player will be allowed a turn until all the questions are answered
* The game ends when all the questions are answered, or when the player quits
* The automatic report generation creates a Game Summary Report
* The process mining log generates the eventLog.csv
* The final score and turn history are presented



