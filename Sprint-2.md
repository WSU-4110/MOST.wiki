## Week 3: Implement Flashcard Logic



## Goals

-Implement core logic for flashcards

-Add/create/delete in memory



## Tasks

-Define FlashCard class

-Implement FlashcardManager (std::vector<Flashcard>)

-Connect UI buttons to logic

-Add form validation (empty fields, etc.)



## Deliverables

Fully working Flashcard UI (data existing in memory)



## Week 4: Implement Quiz Logic



## Goals

-Add in-memory system (std::vector<QuizQuestion>, temporary until file I/O)

-Add multiple-choice template

-load questions from predefined list or flashcards



## Tasks

-Define QuizQuestion, QuizManager, and QuizTemplate

-Show question with options

-Handle answer checking, scores, and moving to next question

-Add basic result summary screen

-Add dropdown in the quiz UI to select template

-Default quiz template is Multiple-choice



## Deliverables

-Basic quiz system working with static data (no file I/O yet)





## Week 5: Add Save \& Load Functionality



## Goals

-Implement local file storage (JSON or custom format)



## Tasks

-Person A: Connect flashcard data to save/load

-Person B: Connect flashcard data to save/load

-Person C: File handler class using QFile / QJsonDocument

-Add buttons: "Save", "Load"

-Save selected template with quiz data



## Deliverables

-Data can be save/loaded locally via file system
