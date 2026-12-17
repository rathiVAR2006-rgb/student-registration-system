# Student Registration & Management System

A simple web app to register students and manage their records, built with HTML, CSS, JavaScript and Supabase.

## Live Demo
https://github.com/rathiVAR2006-rgb/student-registration-system

## Features
- Student registration form with validation (10-digit phone number)
- Dashboard showing all registered students in a table
- Delete student records
- Edit student details
- Search students by name, email, phone, department or college
- Total registered student count
- Data stored in Supabase, so it stays after refresh
- Responsive design for mobile and desktop

## Tech Stack
- **HTML**: page structure and forms
- **CSS**: styling and responsive layout
- **JavaScript**: validation, Supabase connection, CRUD operations
- **Supabase**: PostgreSQL database and backend

## Database
Table: `students`

| Column | Type | Constraint |
|---|---|---|
| id | int8 | Primary key, auto increment |
| name | text | Not null |
| email | text | Not null |
| phone | text | Not null |
| department | text | Not null |
| college | text | Not null |
| created_at | timestamptz | Default now() |

## Project Structure
```
index.html       Registration page
dashboard.html   Student dashboard
style.css        Styling
config.js        Supabase connection
```

## How to Run Locally
1. Download or clone this repository.
2. Open `config.js` and add your own Supabase URL and anon key.
3. Open `index.html` in a browser.

## Author
Rathi