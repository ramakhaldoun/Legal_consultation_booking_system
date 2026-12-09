# ⚖️ Legal Consultation Booking System

A starter web project for client, lawyer, and administrator accounts in a legal-consultation service.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

## Current implementation

- MySQL schema for users, roles, lawyer profiles, specializations, and consultation records
- PHP registration and login pages
- Password hashing and verification
- Role-based redirects for clients, lawyers, and administrators

## Technologies

The current code uses PHP with PDO and MySQL. The forms are written in HTML. No CSS or JavaScript files are present in the current repository snapshot.

## Setup status

Import `db.sql` into MySQL as the starting schema. The PHP pages expect a `config.php` file that provides the database connection; that file is not included in this repository yet, so the application needs that configuration before it can run.
