# Attendance Management System

A simple command-line Attendance Management System built with Python that records attendance based on employees' arrival and departure times.

## Features

- Records attendance for multiple users over multiple days
- Classifies attendance into:
  - Present
  - Half Day
  - Short Attendance
  - Overtime
  - Absent
- Validates invalid time entries
- Displays running attendance statistics
- Shows the final attendance summary

## Technologies Used

- Python 3
- Conditional Statements
- Nested Loops
- User Input
- Counters and Variables

## Project Structure

```
attendance-system/
│
├── attendance.py
└── README.md
```

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/attendance-system.git
```

2. Navigate to the project folder.

```bash
cd attendance-system
```

3. Run the program.

```bash
python attendance.py
```

## Working

The program asks for:

- Morning arrival time
- Leaving time

Based on the entered timings, it categorizes attendance as follows:

| Status | Condition |
|---------|-----------|
| Present | Arrives on or before 8 AM and leaves at 6 PM |
| Half Day | Works only half of the day |
| Short Attendance | Leaves early or works fewer hours |
| Overtime | Works beyond 6 PM |
| Absent | No working hours recorded |

At the end of execution, a complete attendance report is displayed.

## Concepts Practiced

- Nested `for` loops
- `if-elif-else` statements
- Input validation
- Counters
- Variables
- Console-based programming

## Future Improvements

- Store attendance records in CSV or Excel files
- Add employee names and IDs
- Refactor the program using functions
- Develop a graphical user interface using Tkinter
- Store data in a database such as SQLite or MySQL

## License

This project is intended for educational and learning purposes.
