# Library Management System 图书管理系统

A C++ console application for managing library books, readers, and borrowing records, developed in **Dev-C++** and persisted using local text files.

## Project Structure

- `main.cpp` — Program entry point and main application loop.
- `liberary.h` — Core headers, global state declarations, and main class definitions (`Reader`, `Book`, etc.).
- `Books.h` — Book operations, loading/saving from `Book.txt`, and search/lookup functions.
- `Reader.h` — Reader operations, loading/saving from `Reader.txt`, and borrowing/return tracking.
- `Function.h` — Application workflows, interface handling, and reporting/ranking features.
- `Book.txt` — Text data file storing book records.
- `Reader.txt` — Text data file storing reader accounts and active borrowing records.
- `图书管理系统.dev` — Dev-C++ project configuration file.
- `图书管理系统.exe` — Compiled Windows executable.
- `程序设计大作业报告.docx` — Course project report document.

## Getting Started

1. Open `图书管理系统.dev` in **Dev-C++** (or compile `main.cpp` with a C++ compiler supporting C++11 on Windows).
2. Ensure `Book.txt` and `Reader.txt` are present in the working directory so records load properly at startup.
3. Build and run the project, or execute `图书管理系统.exe` on Windows.

## Notes

- Data persistence relies on `Book.txt` and `Reader.txt`; keep backups before running large test edits.
