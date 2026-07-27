# MathMentor - Interactive Math Tutoring App

A modern, student-friendly desktop application for practicing math across multiple topics with adaptive difficulty, progress tracking, and interactive feedback.

## Features

- **User Profiles**: Track multiple students with grade levels and progress
- **6 Math Topics**: Arithmetic, Fractions & Decimals, Algebra, Geometry, Trigonometry, Word Problems
- **3 Difficulty Levels**: Easy, Medium, Hard with adaptive progression
- **Problem Generation**: Unique, procedurally-generated problems each session
- **Adaptive Difficulty**: Auto-adjust based on performance (3 correct → harder, 2 wrong → easier)
- **Hint System**: Up to 3 progressive hints before revealing solutions
- **Progress Dashboard**: Track accuracy, streaks, and weak spots
- **Timed Quiz Mode**: Race against the clock for extra challenge
- **Modern UI**: Clean interface built with customtkinter

## Requirements

- Python 3.11+
- Dependencies: See `requirements.txt`

## Installation

1. Clone or download this project
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Running the App

```bash
python main.py
```

## Project Structure

```
MathMentor/
├── main.py                    # Entry point
├── gui/
│   ├── app.py                 # Main application controller
│   ├── login_screen.py        # User login/creation
│   ├── topic_select_screen.py # Topic & difficulty selection
│   ├── practice_screen.py     # Main problem practice interface
│   ├── dashboard_screen.py    # Progress and stats view
│   └── colors.py              # UI color scheme
├── core/
│   ├── problem_generator.py   # Problem generation by topic/difficulty
│   ├── solution_checker.py    # Answer verification using sympy
│   └── hint_engine.py         # Progressive hint generation
├── data/
│   ├── db.py                  # SQLite database operations
│   └── models.py              # Data classes (User, Attempt, Topic)
├── tests/
│   ├── test_problem_generator.py
│   └── test_solution_checker.py
├── requirements.txt           # Python dependencies
└── README.md                  # This file

## Usage

1. **Create Profile**: Enter your name and select grade level on login
2. **Select Topic**: Choose a math topic and difficulty level
3. **Practice**: Answer problems with hints available
4. **View Progress**: Check dashboard to see stats and improvement areas

## Notes

- Database (mathmentor.db) is created automatically in data/ folder
- All problems are generated procedurally - unique each session
- Accuracy threshold for "weak spots" is 70%
- Adaptive difficulty: 3 correct bumps up, 2 wrong bumps down

## Testing

Run tests with:
```bash
pytest tests/
```
