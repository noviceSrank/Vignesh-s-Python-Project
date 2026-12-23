# Vignesh-s-Python-Project
My very first Python projects :)

# Rock paper scissor game: GAME#1
"""# Rock Paper Scissors

A simple two-player command-line game. Each player chooses `scissor`, `paper`,
or `rock` to play a round. Choices are case-insensitive.

## How to play

Run this Python file, then enter a choice when prompted for each player.
Matching choices result in a draw; the round winner earns one point. The first
player to reach 3 points wins. Invalid choices are rejected.

The game uses Python's built-in `input()` and requires no additional packages.
"""


# Parking lot system game: 
# Parking Lot System

'A simple Python command-line program for managing parking spaces, vehicle occupancy, and parking fees.'

## Features

'''- Park and remove two-wheelers (`2w`) and four-wheelers (`4w`).
- Track parking availability across Basement, Ground, 1st, 2nd, 3rd, and 4th floors.
- Restrict two-wheelers to the 3rd and 4th floors.
- Calculate a fee using the selected floor's hourly rate.
- Display the current occupancy status.'''

## Parking rates

'''| Floor | 2-wheelers | 4-wheelers |
| --- | ---: | ---: |
| Basement | Not available | $10/hour |
| Ground | Not available | $12/hour |
| 1st | Not available | $15/hour |
| 2nd | Not available | $18/hour |
| 3rd | $45/hour | $20/hour |
| 4th | $55/hour | $25/hour |''' 

'Each available vehicle-type area has 8 spaces. The configured 2nd-floor 2-wheeler rate is $0, but its capacity is 0, so it is unavailable.'

## Requirements

'- Python 3'

## Run

'Save the original program as `parking_lot.py`, then run:'

'```bash'
'python parking_lot.py'
'```'''

## Menu

'1. **Park Vehicle:** Enter `2w` or `4w` and a floor.'
'2. **Remove Vehicle:** Enter the vehicle type, floor, and number of hours to calculate the fee.'
'3. **Show Status:** Display occupied and total spaces on each floor.'
'4. **Exit:** Close the program.'

## Notes

'' 'Occupancy is held in memory and resets when the program exits. The removal flow asks for the number of hours; the program does not record arrival times.'''

# Rock Paper Scissors Game Against Computer

## Description
This is a simple beginner-friendly Rock Paper Scissors game built using Python. The player competes against the computer, which randomly selects a move for each round. The game follows the classic Rock Paper Scissors rules and keeps track of the score until either the player or the computer reaches 3 points.

## How to Play
1. Run the Python script.
2. Enter `rock`, `paper`, or `scissor` to make your move.
3. The computer will randomly choose its move.
4. The game will display the result of the round and update the score.
5. The game ends when either the player or the computer reaches 3 points.

You can also type `quit` to exit the game.

## Rules
- Rock beats Scissors.
- Paper beats Rock.
- Scissors beats Paper.
- Choosing the same move results in a tie.

## Features
- Random computer moves.
- Score tracking for both the player and computer.
- First to 3 points wins.
- Input validation for invalid choices.
- Simple and beginner-friendly Python code.

## Example
```text
Choose rock, paper, or scissor (or type quit): rock
Computer chose: scissors
You win this round!
Score -> You: 1 | Computer: 0
```

## Requirements
- Python 3.x

## Concepts Used
This project demonstrates basic Python programming concepts, including variables, conditionals, loops, dictionaries, random selection, and user input handling.

## Project Goal
The goal of this project is to practice Python fundamentals by building a simple interactive game where the player competes against the computer.

# ClearClause

A privacy-focused agreement reader that helps users understand terms and conditions before accepting them. Its only a prototype. Can make mistakes.

## Features

- **Analyze** – Detects fees, renewals, cancellation rules, refunds, privacy conditions and legal terms.
- **Compare** – Highlights added, removed and modified clauses between two agreements.
- **Before You Agree** – Generates an interactive checklist of questions to consider.
- **Source Evidence** – Shows original quotations and their locations.
- **OCR** – Reads scanned documents and images locally.
- **Private History** – Optional browser-based saving with deletion controls.
- **Offline Processing** – No API keys, accounts or external AI services required.

## Supported Files

- PDF
- DOCX
- ODT
- RTF
- TXT
- HTML
- Images (PNG, JPG, JPEG and more)

## How to Run

1. Download the ClearClause HTML file.
2. Open it in a modern web browser.
3. Choose Analyze, Compare or Before You Agree.
4. Upload a document or paste agreement text.

## Technology

- HTML, CSS and JavaScript
- Rule-based text analysis
- Local OCR
- Clause matching and version comparison
- Browser-based document processing

## Privacy

Documents are processed on the user's device. Saving history is optional.

## Disclaimer

ClearClause is an educational prototype. It may miss or misinterpret clauses and does not provide legal advice. Always verify important findings against the original agreement.

## Project

Developed for the SI Competition.

**Read the terms. See the changes. Decide with context.**
