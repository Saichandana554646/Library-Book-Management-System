# Library Book Management System

A menu-driven **Core Java console application** for managing library members, book records, and borrowing activities. The application separates library operations into model, service, repository, and exception packages, with text files used to retain data between runs.

## Features

- **Librarian operations:** Register members, add books, view the catalogue, issue and return books, and generate library reports.
- **Member access:** View a member profile, browse available books, and check personal borrowing history.
- **Borrowing rules:** A member can have up to **two active loans**, and each physical book copy can have only **one active loan**.
- **Loan tracking:** Maintain issued and returned loan statuses and borrowing history.
- **Library reports:** View totals for members, book copies, active and returned loans, available copies, and distinct authors.
- **Persistent storage:** Save member, book, loan, and report data in text files.
- **Input and error handling:** Validate menu input and handle missing records, unavailable books, and other application errors.

## Technology

- Java (JDK 21)
- Java Collections: `List`, `ArrayList`, `HashSet`
- Java I/O and NIO file handling
- Console input using `Scanner`

## Project Structure

```text
Library-Book-Management-System/
├── src/
│   └── com/library/
│       ├── Main.java
│       ├── exception/
│       │   ├── BookNotAvailableException.java
│       │   ├── BookNotFoundException.java
│       │   └── MemberNotFoundException.java
│       ├── model/
│       │   ├── Book.java
│       │   ├── Librarian.java
│       │   ├── Loan.java
│       │   ├── LoanStatus.java
│       │   ├── Member.java
│       │   └── User.java
│       ├── repository/
│       │   └── FileManager.java
│       └── service/
│           └── LibraryService.java
├── data/
│   ├── books.txt
│   ├── loans.txt
│   ├── members.txt
│   └── report.txt
├── project-info.txt
└── README.md
```

## Requirements

- JDK 21
- Eclipse, IntelliJ IDEA, or VS Code with Java support

## Run the Application

1. Clone or download this repository.
2. Open the project in your Java IDE.
3. Make sure JDK 21 is configured.
4. Locate `src/com/library/Main.java`.
5. Run `Main.java` as a Java application.
6. Use the console menu to select **Librarian** or **Member** operations.

The application starts with the main menu and loads existing records from the `data` directory.

## Data Files

The application reads and writes the following files:

| File | Purpose |
|---|---|
| `data/members.txt` | Stores registered member records |
| `data/books.txt` | Stores book details |
| `data/loans.txt` | Stores loan records and their statuses |
| `data/report.txt` | Stores a generated library summary when the report is saved |

The `data` directory is created automatically when the application starts. Keep it in the project working directory so saved records remain available across runs.

## Core Java Concepts Demonstrated

Object-Oriented Programming, encapsulation, inheritance, abstraction, polymorphism, classes and objects, interfaces through collection types, `ArrayList`, `HashSet`, enums, custom exceptions, exception handling, file handling, `Scanner`, loops, conditional statements, and Java Streams.

---

**A Core Java learning project demonstrating object-oriented design, collection handling, exception management, and file-based persistence.**
