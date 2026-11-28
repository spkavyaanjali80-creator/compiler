💻 Automatic FIRST and FOLLOW Set Generator

📌 Project Overview

The Automatic FIRST and FOLLOW Set Generator is a Compiler Design project developed using Python. It automatically calculates the FIRST and FOLLOW sets for the non-terminals of a given context-free grammar.

This project helps students understand important concepts of compiler construction and simplifies the process of calculating FIRST and FOLLOW sets manually.

🎯 Objectives

- To automate FIRST set calculation.
- To automate FOLLOW set calculation.
- To accept context-free grammar as input.
- To display the calculated results in a structured table.
- To understand the role of FIRST and FOLLOW sets in compiler design.

✨ Features

- Grammar input through a user interface.
- Automatic FIRST set calculation.
- Automatic FOLLOW set calculation.
- Support for multiple grammar production rules.
- Displays results in a formatted table.
- Simple and user-friendly interface.

🛠️ Technologies Used

Technology| Purpose
Python| Programming language
Google Colab| Development environment
IPyWidgets| User interface
HTML| Formatted result display

⚙️ Working Procedure

1. Enter the context-free grammar into the input area.
2. Click the Calculate FIRST & FOLLOW button.
3. The program identifies the non-terminals and production rules.
4. It calculates the FIRST sets.
5. It calculates the FOLLOW sets.
6. The results are displayed in a structured table.

📊 Sample Grammar

E  -> T E'
E' -> + T E' | ε
T  -> id
T  -> ( E )

📋 Sample Output

Non-Terminal| FIRST| FOLLOW
E| { id, ( }| { ), $ }
E'| { +, ε }| { ), $ }
T| { id, ( }| { +, ), $ }

🚀 Applications

- Compiler construction.
- Syntax analysis.
- LL(1) parsing.
- Understanding context-free grammars.
- Academic learning and practice.

🔮 Future Enhancements

- Add LL(1) parsing table generation.
- Support more grammar formats.
- Improve error handling.
- Develop a standalone web-based interface.
- Add step-by-step calculation explanations.

👩‍💻 Developed By

S.P. Kavyanjali

B.Tech – Artificial Intelligence and Machine Learning
Sanskriti University

📧 Contact

Email: spkavyaanjali80@gmail.com

⭐ This project demonstrates the practical application of Compiler Design concepts using Python.
