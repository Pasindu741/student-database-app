# Student Database App

## Description
A simple console-based Java application using JDBC to manage student records (add, view, update, delete).

## Requirements
- Java 8+
- MySQL

## Setup Instructions
1. Create the database:
   ```sql
   CREATE DATABASE studentdb;
   USE studentdb;
   CREATE TABLE students (
       id INT PRIMARY KEY AUTO_INCREMENT,
       name VARCHAR(100) NOT NULL,
       age INT,
       grade VARCHAR(10)
   );
