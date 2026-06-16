# Online Course Enrollment Database Practice

This repository contains the solution to the Online Course Enrollment system practice mission. It includes table schema definitions, sample data population, and various SQL queries covering advanced topics like joins, aggregations, and data manipulation.

## File Contents

- `postgre.sql`: Contains the DDL, DML, and all 15 practice queries implemented in PostgreSQL.

## Database Schema

### `students`
- `student_id`: INTEGER (PK)
- `first_name`: VARCHAR(50)
- `last_name`: VARCHAR(50)
- `email`: VARCHAR(100)
- `phone`: VARCHAR(20)
- `country`: VARCHAR(50)
- `enrollment_date`: DATE

### `courses`
- `course_id`: INTEGER (PK)
- `course_title`: VARCHAR(150)
- `category`: VARCHAR(50)
- `price`: DECIMAL(10, 2)
- `instructor`: VARCHAR(100)
- `published_year`: INTEGER

### `enrollments`
- `enrollment_id`: INTEGER (PK)
- `student_id`: INTEGER (FK)
- `course_id`: INTEGER (FK)
- `enrollment_date`: DATE
- `progress_percentage`: INTEGER
- `paid_amount`: DECIMAL(10, 2)

## Practice Summary

The `postgre.sql` file demonstrates:
1. Handling `NULL` values with `COALESCE`.
2. Sorting, pagination (`LIMIT`/`OFFSET`), and data updates/deletions.
3. Advanced grouping (`GROUP BY`, `HAVING`).
4. Complex joins (`INNER`, `LEFT`, `RIGHT`, `FULL`).
5. Date-based analysis and data aggregation.
