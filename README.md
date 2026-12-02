# Libtrack_ApurvaJain
Library Management System using Python
# LibTrack: Library Management System

## What the Code Does

LibTrack is a menu-driven Python application designed to handle book records and borrowing activities in a small university library. Users can operate the system through a menu containing 12 different options. All records are stored in CSV files, ensuring that the information remains محفوظ even after the program is closed.

## Main Features

- Add, delete, display and search books using their ID, title or author's name.
- Prevent duplicate book IDs and display a warning if the same title and author are already registered.
- Issue books only when copies are available. The return deadline is set to 14 days from the issue date.
- Accept returned books and calculate a fine of Rs. 5 for each overdue day.
- Maintain a first-come, first-served reservation list for unavailable books.
- Generate reports for books with low availability (1 or fewer copies) and books issued most frequently.

## How It Works

- The `load_records()` and `save_records()` functions are used to retrieve and store information in CSV files.
- Available copies are calculated by subtracting the number of books currently issued from the total number of copies.
- The `calculate_fine()` function finds the number of overdue days by comparing the due date with the return date and calculates the fine at Rs. 5 per day.
- The `main()` function continuously displays the menu until the user chooses the Exit option.
- Input validation is used to handle empty fields, incorrect numbers and invalid phone numbers. Users are asked to enter the information again if it is incorrect.

## Files Used

The program automatically creates the following CSV files:

- `books.csv` – Contains book details and available inventory information.
- `loans.csv` – Stores book issue and return records.
- `reservations.csv` – Maintains the reservation details of students.

## How to Run

Run the following command in the terminal:

`python libtrack.py`

## Python Concepts Used

The project makes use of several Python programming concepts, including:

- Variables and data types
- Conditional statements (if, elif, else)
- Loops (for and while)
- Lists and dictionaries
- User-defined functions
- CSV file handling
- Exception handling using try-except
- Python modules such as `csv` and `datetime`

## How I Tested the Program

The following test cases were performed to verify the program:

1. Added a book and tried registering another book with the same ID. The system rejected the duplicate ID.
2. Entered `abc` instead of a valid menu option. The program displayed an error message and continued running.
3. Returned a book 6 days after its due date. The system calculated 6 overdue days and a fine of Rs. 30.
4. Tried reserving a book when no copies were available. The reservation was saved with waiting-list position 1.
