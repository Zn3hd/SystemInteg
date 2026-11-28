# System Integration: Student Records

A small Laravel exercise for saving and listing student records. The app lives in the `sample_system/` folder.

## What it does

- A form to add a student: first name, last name, middle name and gender
- Checks that first name and last name are filled in
- Rejects a student who already exists with the same name and gender
- A page that lists all saved students

## Routes

| Route | What it does |
|---|---|
| `/student` | Shows the add-student form |
| `/student/store` (POST) | Validates and saves a student |
| `/student/data` | Lists all students |

## Tech stack

PHP, Laravel, Blade templates, Laravel Sanctum (installed with the starter), Vite.

## Setup

1. `cd sample_system`
2. Copy `.env.example` to `.env` and set your database details.
3. Run `composer install` and `npm install`.
4. Run `php artisan key:generate`, then `php artisan serve`.

Note: the repo has no migration for the `students` table, so you need to create it yourself in your database. Its columns are `StudentID`, `FirstName`, `LastName`, `MiddleName`, `Email`, `Gender`, `Mobile`, `Address` and the timestamps.

This repo was a learning exercise, so it has no tests or sign-in screen.
