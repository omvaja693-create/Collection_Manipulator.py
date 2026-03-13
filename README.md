# 🎓 Student Data Organizer

A clean and interactive **Python CLI application** for managing ***student records*** — add, display, update, delete, and explore student data all from the terminal.

---

## 📌 Project Overview

**Student Data Organizer** is a terminal-based Python program that allows users to manage a ***complete student database*** using a simple menu-driven interface. Built entirely with **Python's built-in data structures**, the program stores student records as ***dictionaries inside a list***, supporting full **CRUD operations** — *Create, Read, Update, and Delete* — without any external libraries or databases.

Each student record holds a ***unique ID***, *name*, *age*, *grade*, *date of birth*, and *subjects* — all managed interactively through the terminal.

---

## ✨ Features

- ➕ **Add Student** — Collect and store ***complete student details*** including ID, name, age, grade, DOB, and subjects
- 📋 **Display All Students** — View a *formatted list* of all currently stored student records
- ✏️ **Update Student Information** — Modify a *specific field* of any student record by their ***unique Student ID***
- 🗑️ **Delete Student** — *Permanently remove* a student record by their ***Student ID***
- 📚 **Display Subjects Offered** — View the ***subjects list*** of all enrolled students
- 🚪 **Exit** — *Cleanly exit* the program
- ⚠️ **Invalid Input Handling** — Catches *unrecognized choices* using `case _` and re-prompts the user

---

## 🖥️ Program Walkthrough

### Step 1 — Main Menu (Program Interface)

When the program launches, the ***welcome message*** and **main navigation menu** are displayed with all **6 available options** and a choice prompt.

![Main Menu](outputs/main_menu.PNG)

---

### Step 2 — Case 1: Add Student

Selecting **`1`** prompts the user to enter ***complete student details*** — Student ID, Name, Age, Grade, Date of Birth, and Subjects. The record is stored as a ***dictionary*** and appended to the `students` list.

> Example: Student **ID 101**, Name **om**, Age **18**, Grade **A**, Subjects **Maths, Science, SS** — added successfully.

![Add Student](outputs/case1.PNG)

---

### Step 3 — Case 2: Display All Students

Selecting **`2`** displays all ***currently stored student records*** in a clean, *pipe-separated* single-line format per student. If no students exist, an *appropriate message* is shown.

![Display All Students](outputs/case2.PNG)

---

### Step 4 — Case 3: Update Student Information

Selecting **`3`** prompts for a ***Student ID*** to locate the record. Once found, a ***nested sub-menu*** allows the user to update one of four fields — *Name*, *Age*, *Grade*, or *Subjects* — using a second `match-case` block.

> Example: Student **ID 101** — Name updated from **om** to **Om** successfully.

![Update Student](outputs/case3.PNG)

---

### Step 5 — Case 4: Delete Student

Selecting **`4`** prompts for a ***Student ID*** to locate and *permanently remove* the record from the list. If the ID is not found, an *appropriate message* is displayed.

> Example: Student **ID 101** deleted successfully.

![Delete Student](outputs/case4.PNG)

---

### Step 6 — Case 5: Display Subjects Offered

Selecting **`5`** iterates through all student records and displays the ***subjects*** each student is enrolled in. If no students exist, a *"No subjects available"* message is shown.

![Display Subjects](outputs/case5.PNG)

---

### Step 7 — Case 6: Exit

Selecting **`6`** ***exits*** the program with a farewell message.

![Exit](outputs/case6.PNG)

---

### Step 8 — Invalid Input Handling

If the user enters a number outside the valid range (e.g., **`10`**), the `case _` default branch catches it and displays ***"Invalid choice"*** — then *loops back* to the main menu without crashing.

![Invalid Input](outputs/invalid_input.PNG)

---

## 🧠 Concepts Used

- 📦 **Lists & Dictionaries** — Student records stored as ***dictionaries inside a list*** for structured, flexible data management
- 🔀 **Python `match-case` Control Flow** — Used for *both* the ***main menu*** and the ***nested update sub-menu***
- 🔁 **`for` Loop with Search Logic** — Iterates through the list to *find, update, or delete* records by Student ID
- 🏷️ **f-Strings** — Used for *clean, formatted* display of student records in a readable layout
- 🔁 **`while True` Loop** — Keeps the program *running continuously* until the user exits
- 🛡️ **Flag-Based Search (`found`)** — Boolean `found` flag *gracefully handles* cases where a Student ID does not exist
- 💻 **CLI Programming** — Interactive terminal interface using `input()` and `print()`

---

## ▶️ How to Run (Windows Friendly)

**Requirements:**
- ***Python 3.10 or higher*** (required for `match-case` support)
- No external libraries needed — uses ***built-in Python only***

**Run the program:**
```bash
python Collection_Manipulator.py
```

> 💡 All student data is stored ***in memory*** during the session. Data is *not persisted* after the program exits.

---

## 📂 Project Structure

```
student-data-organizer/
│
├── Collection_Manipulator.py   # Main Python source file
├── README.md                   # Project documentation
└── outputs/                    # Screenshots of program output
    ├── main_menu.PNG
    ├── case1.PNG
    ├── case2.PNG
    ├── case3.PNG
    ├── case4.PNG
    ├── case5.PNG
    ├── case6.PNG
    └── invalid_input.PNG
```

---

## 🔮 Future Improvements

- 💾 ***File Persistence*** — Save and load student records using ***JSON*** or ***CSV*** files so data survives after exit
- 🔍 ***Search by Name*** — Add a *name-based search* feature in addition to ID-based lookup
- 📊 ***Grade Statistics*** — Display ***average age***, *grade distribution*, or *top students* by grade
- 🔐 ***Input Validation*** — Add `try-except` blocks to handle *non-integer inputs* and *empty fields* gracefully
- 🗃️ ***Database Integration*** — Connect to ***SQLite*** for robust, persistent student data storage
- 🖥️ ***GUI Version*** — Build a *graphical interface* using `tkinter` for non-technical users

---

## 📜 License

This project is licensed under the **MIT License** — *free to use, modify, and distribute.*

---

> Built with 🐍 **Python** & 📦 **Lists & Dictionaries**