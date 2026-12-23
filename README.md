# Attendance Tracker

A Laravel app for keeping your own attendance and working out your salary from it. Mark each day on a calendar, and the app calculates the month's pay and creates a PDF salary slip.

## Features

- Mark days as present, absent, holiday or overtime on a calendar, and unmark them
- Monthly salary worked out from your attendance
- PDF salary slip for any month
- Record a month's salary as credited, then add and delete expenses to see what is left

## Built with

- PHP 8.1+ and Laravel 10
- MySQL
- Blade
- [Laravel DomPDF](https://github.com/barryvdh/laravel-dompdf) for salary slips

## Setup

You need PHP 8.1 or newer, Composer and MySQL.

1. Get the code and install the packages:

   ```bash
   git clone https://github.com/renugangwar1/attendance_tracker.git
   cd attendance_tracker
   composer install
   ```

2. Create your settings file and app key:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

3. Create an empty MySQL database, then set its name and login in `.env`:

   ```env
   DB_DATABASE=attendance_tracker
   DB_USERNAME=root
   DB_PASSWORD=
   ```

4. Create the tables, start the app and open <http://127.0.0.1:8000>:

   ```bash
   php artisan migrate
   php artisan serve
   ```

## Getting started

1. Register and log in.
2. Open **Setup** and enter your name, monthly salary and working days per month. Use the same email you registered with.
3. Mark your days on the calendar.
4. Open the salary pages to see the calculation or download the slip.

## How the salary is calculated

- A fixed provident fund amount of ₹1,800 is taken off the monthly salary, and the rest is divided by your working days. This is the pay for each present day.
- Each overtime day is paid at the full daily rate, without the provident fund deduction.
- Absent days are not paid. Working days you have not marked count as present.

## Good to know

This is a personal project. The attendance and salary pages do not check who owns the record, so do not host it for several people yet.
