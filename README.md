Quiz Application

The Quiz Application is a simple Python console-based project that allows users to answer multiple-choice questions and receive a final score based on their performance.

This project demonstrates the use of:

- Lists
- Dictionaries
- Loops
- Nested Loops
- Conditional Statements (if-else)
- User Input
- Score Calculation
- Percentage Calculation

---

Features

- Displays multiple-choice questions
- Accepts user answers
- Checks correctness of answers
- Calculates score automatically
- Displays final result and percentage
- Shows correct answer when the user answers incorrectly

---

Technologies Used

- Python 3

---

Project Structure

quiz_application.py
README.md

---

Data Structure Used

Each question is stored as a dictionary:

{
    "question": "What is the capital of India?",
    "options": [
        "A. Delhi",
        "B. Mumbai",
        "C. Chennai",
        "D. Kolkata"
    ],
    "answer": "A"
}

Multiple questions are stored inside a list:

quiz = [
    {...},
    {...},
    {...}
]

Structure:

List
 └── Dictionary
      ├── Question
      ├── Options (List)
      └── Answer

---

How to Run

1. Install Python 3.
2. Save the code as "quiz_application.py".
3. Open Terminal or Command Prompt.
4. Run the following command:

python quiz_application.py

---

Sample Output

===== QUIZ APPLICATION =====

What is the capital of India?
A. Delhi
B. Mumbai
C. Chennai
D. Kolkata

Enter Answer: A

Correct

Which language is used for AI?
A. Python
B. HTML
C. CSS
D. XML

Enter Answer: B

Wrong. Correct Answer: A

===== RESULT =====
Score: 1 / 2
Percentage: 50.0 %
