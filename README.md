# Coded-pad

A web-based notepad application where users can create and access notes using a unique access code. Notes can optionally be protected with a password.

## Features

- Create notes with a unique access code
- Password-protect notes
- Edit and save notes in a browser-based editor

## Tech Stack

- Java Servlets (Jakarta EE 6)
- JSP (JavaServer Pages)
- MySQL
- JSTL

## Prerequisites

- JDK 11+
- Apache Tomcat 10+
- MySQL 8+

## Database Setup

1. Create a MySQL database named `codedpad`
2. Create the `notes` table:

```sql
CREATE TABLE notes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    access_code VARCHAR(255) NOT NULL UNIQUE,
    content TEXT,
    password VARCHAR(255)
);
```

## Configuration

Update the database credentials in each servlet if needed (default is `root`/`root`):

```java
private static final String DB_URL = "jdbc:mysql://localhost:3306/codedpad";
private static final String DB_USER = "root";
private static final String DB_PASSWORD = "root";
```

## Running the App

1. Import the project into Eclipse as a Dynamic Web Project
2. Add the project to a Tomcat server
3. Start the server and navigate to `http://localhost:8080/Coded-pad`
