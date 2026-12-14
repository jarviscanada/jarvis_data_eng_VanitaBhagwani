

# Introduction

This project focuses on database management and SQL query development using PostgreSQL. It uses a recreational club database to demonstrate how relational databases organize and manage information about members, facilities, and bookings. The objective is to understand database structures, establish relationships between tables, and retrieve meaningful information using SQL queries. The project covers Data Definition Language (DDL), Data Manipulation Language (DML), data filtering, joins, aggregate functions, and other SQL operations. PostgreSQL is used as the relational database management system, while Docker provides the database environment. Git and GitHub are used for version control and project documentation. This project helps develop practical SQL skills by applying database concepts to a realistic club management scenario.

# SQL Queries

## Table Setup (DDL)

### Overview

DDL stands for Data Definition Language. It is used to define and manage the structure of database objects, such as tables.

For this exercise, three tables are created using the CREATE TABLE statement:

1. Members
2. Facilities
3. Bookings

### 1. Members Table

The Members table stores information about club members.

**Columns:**
- `memid`: Unique member ID (Primary Key).
- `surname`: Member's last name.
- `firstname`: Member's first name.
- `address`: Member's address.
- `zipcode`: Member's postal code.
- `telephone`: Member's phone number.
- `recommendedby`: ID of the member who recommended them (Foreign Key).
- `joindate`: Date and time the member joined.

**Constraints:**
- `members_pk`: Primary key on `memid`.
- `fk_members_recommendedby`: Self-referencing foreign key on `recommendedby`, referencing `members(memid)`.
- `ON DELETE SET NULL`: Sets `recommendedby` to NULL if the referenced member is deleted.

### 2. Facilities Table

The Facilities table stores information about the club's facilities and their costs.

**Columns:**
- `facid`: Unique facility ID (Primary Key).
- `name`: Facility name.
- `membercost`: Cost charged to members.
- `guestcost`: Cost charged to guests.
- `initialoutlay`: Initial setup or investment cost.
- `monthlymaintenance`: Monthly maintenance cost.

**Constraints:**
- `facilities_pk`: Primary key on `facid`.

### 3. Bookings Table

The Bookings table stores reservations made by members for club facilities.

**Columns:**
- `bookid`: Unique booking ID (Primary Key).
- `facid`: Facility ID (Foreign Key).
- `memid`: Member ID (Foreign Key).
- `starttime`: Booking start date and time.
- `slots`: Number of booking slots.

**Constraints:**
- `bookings_pk`: Primary key on `bookid`.
- `fk_bookings_facid`: Foreign key referencing `facilities(facid)`.
- `fk_bookings_memid`: Foreign key referencing `members(memid)`.

### Relationships

- One member can make multiple bookings.
- One facility can have multiple bookings.
- A member can recommend another member.

### Primary Key and Foreign Key

- **Primary Key (PK):** Uniquely identifies each record in a table. It cannot contain duplicate or NULL values.
- **Foreign Key (FK):** Creates a relationship between tables by referencing a key in another table. It helps maintain referential integrity.

### Data Types

- `INTEGER`: Stores whole numbers.
- `VARCHAR(n)`: Stores variable-length text up to the specified character limit.
- `NUMERIC`: Stores exact numeric values, suitable for costs.

- `TIMESTAMP`: Stores date and time values.

# SQL Queries

The following queries cover data modification, filtering, joins, aggregation, and string operations using the PostgreSQL club database.

## 1. Modifying Data

###### Question 1: Insert some data into a table

Add a new facility named Spa to the Facilities table.

```sql
INSERT INTO cd.facilities
    (facid, name, membercost, guestcost, initialoutlay, monthlymaintenance)
VALUES
    (9, 'Spa', 20, 30, 100000, 800);
```

###### Question 2: Insert calculated data into a table

Insert a Spa facility while automatically generating the next facility ID.

```sql
INSERT INTO cd.facilities
    (facid, name, membercost, guestcost, initialoutlay, monthlymaintenance)
SELECT
    (SELECT MAX(facid) FROM cd.facilities) + 1,
    'Spa', 20, 30, 100000, 800;
```

###### Question 3: Update existing data

Correct the initial outlay of the second tennis court.

```sql
UPDATE cd.facilities
SET initialoutlay = 10000
WHERE facid = 1;
```

###### Question 4: Update a row based on another row

Increase the member and guest costs of the second tennis court by 10% compared with the first tennis court.

```sql
UPDATE cd.facilities AS facs
SET
    membercost = (
        SELECT membercost * 1.1
        FROM cd.facilities
        WHERE facid = 0
    ),
    guestcost = (
        SELECT guestcost * 1.1
        FROM cd.facilities
        WHERE facid = 0
    )
WHERE facs.facid = 1;
```

###### Question 5: Delete all bookings

Delete all records from the Bookings table.

```sql
DELETE FROM cd.bookings;
```

###### Question 6: Delete a specific member

Delete member 37 from the Members table.

```sql
DELETE FROM cd.members
WHERE memid = 37;
```

## 2. Basic Queries

###### Question 7: Filter facilities by member cost and maintenance

Retrieve facilities that charge members a fee that is less than 1/50th of their monthly maintenance cost.

```sql
SELECT facid, name, membercost, monthlymaintenance
FROM cd.facilities
WHERE membercost > 0
  AND membercost < monthlymaintenance / 50.0;
```

###### Question 8: Search for facilities by name

Retrieve all facilities containing the word 'Tennis' in their name.

```sql
SELECT *
FROM cd.facilities
WHERE name LIKE '%Tennis%';
```

###### Question 9: Match multiple facility IDs

Retrieve facility details for facility IDs 1 and 5 without using OR.

```sql
SELECT *
FROM cd.facilities
WHERE facid IN (1, 5);
```

###### Question 10: Work with dates

Retrieve members who joined after the start of September 2012.

```sql
SELECT memid, surname, firstname, joindate
FROM cd.members
WHERE joindate >= '2012-09-01';
```

###### Question 11: Combine results using UNION

Create a combined list of all member surnames and facility names.

```sql
SELECT surname
FROM cd.members

UNION

SELECT name
FROM cd.facilities;
```

## 3. Joins and Subqueries

###### Question 12: Retrieve members' booking start times

Retrieve the booking start times for members named David Farrell.

```sql
SELECT bks.starttime
FROM cd.bookings AS bks
INNER JOIN cd.members AS mems
    ON mems.memid = bks.memid
WHERE mems.firstname = 'David'
  AND mems.surname = 'Farrell';
```

###### Question 13: Retrieve tennis court booking times

Retrieve the start times and names of tennis court bookings on September 21, 2012, ordered by start time.

```sql
SELECT bks.starttime AS start, facs.name
FROM cd.facilities AS facs
INNER JOIN cd.bookings AS bks
    ON facs.facid = bks.facid
WHERE facs.name IN ('Tennis Court 1', 'Tennis Court 2')
  AND bks.starttime >= '2012-09-21'
  AND bks.starttime < '2012-09-22'
ORDER BY bks.starttime;
```

###### Question 14: List all members and their recommenders

Display all members along with the names of the members who recommended them. Include members without a recommender.

```sql
SELECT
    mems.firstname AS memfname,
    mems.surname AS memsname,
    recs.firstname AS recfname,
    recs.surname AS recsname
FROM cd.members AS mems
LEFT JOIN cd.members AS recs
    ON recs.memid = mems.recommendedby
ORDER BY mems.surname, mems.firstname;
```

###### Question 15: List members who recommended others

Retrieve a unique list of members who have recommended another member.

```sql
SELECT DISTINCT
    recs.firstname,
    recs.surname
FROM cd.members AS mems
INNER JOIN cd.members AS recs
    ON recs.memid = mems.recommendedby
ORDER BY recs.surname, recs.firstname;
```

###### Question 16: Retrieve members and recommenders using a subquery

Display each member's full name and their recommender's full name without using JOIN.

```sql
SELECT DISTINCT
    mems.firstname || ' ' || mems.surname AS member,
    (
        SELECT recs.firstname || ' ' || recs.surname
        FROM cd.members AS recs
        WHERE recs.memid = mems.recommendedby
    ) AS recommender
FROM cd.members AS mems
ORDER BY member;
```

## 4. Aggregate Queries

###### Question 17: Count recommendations

Count how many recommendations each member has made.

```sql
SELECT recommendedby, COUNT(*)
FROM cd.members
WHERE recommendedby IS NOT NULL
GROUP BY recommendedby
ORDER BY recommendedby;
```

###### Question 18: Calculate total slots booked per facility

Calculate the total number of booking slots for each facility.

```sql
SELECT facid, SUM(slots) AS "Total Slots"
FROM cd.bookings
GROUP BY facid
ORDER BY facid;
```

###### Question 19: Calculate total slots booked in September 2012

Calculate the total booking slots for each facility during September 2012, ordered by the total number of slots.

```sql
SELECT facid, SUM(slots) AS "Total Slots"
FROM cd.bookings
WHERE starttime >= '2012-09-01'
  AND starttime < '2012-10-01'
GROUP BY facid
ORDER BY SUM(slots);
```

###### Question 20: Calculate total slots per facility per month

Calculate the total number of booking slots for each facility for every month in 2012.

```sql
SELECT
    facid,
    EXTRACT(MONTH FROM starttime) AS month,
    SUM(slots) AS "Total Slots"
FROM cd.bookings
WHERE EXTRACT(YEAR FROM starttime) = 2012
GROUP BY facid, month
ORDER BY facid, month;
```

###### Question 21: Count members who have made bookings

Count the distinct members, including guests, who have made at least one booking.

```sql
SELECT COUNT(DISTINCT memid)
FROM cd.bookings;
```

###### Question 22: Find each member's first booking

Retrieve each member's name, ID, and first booking after September 1, 2012.

```sql
SELECT
    mems.surname,
    mems.firstname,
    mems.memid,
    MIN(bks.starttime) AS starttime
FROM cd.bookings AS bks
INNER JOIN cd.members AS mems
    ON mems.memid = bks.memid
WHERE bks.starttime >= '2012-09-01'
GROUP BY mems.surname, mems.firstname, mems.memid
ORDER BY mems.memid;
```

###### Question 23: Display total member count using a window function

Display every member's name along with the total number of members.

```sql
SELECT
    COUNT(*) OVER() AS count,
    firstname,
    surname
FROM cd.members
ORDER BY joindate;
```

###### Question 24: Generate a numbered list of members

Generate a sequential row number for each member, including guests, ordered by joining date.

```sql
SELECT
    ROW_NUMBER() OVER(ORDER BY joindate) AS row_number,
    firstname,
    surname
FROM cd.members
ORDER BY joindate;
```

###### Question 25: Find the facility with the highest number of booked slots

Return the facility ID and total slots for the facility with the highest bookings. Include ties if they occur.

```sql
SELECT facid, total
FROM (
    SELECT
        facid,
        SUM(slots) AS total,
        RANK() OVER(ORDER BY SUM(slots) DESC) AS ranking
    FROM cd.bookings
    GROUP BY facid
) AS ranked
WHERE ranking = 1;
```

## 5. String Operations

###### Question 26: Format member names

Display all member names in the format 'Surname, Firstname'.

```sql
SELECT surname || ', ' || firstname AS name
FROM cd.members;
```

###### Question 27: Find telephone numbers containing parentheses

Retrieve member IDs and telephone numbers containing parentheses, ordered by member ID.

```sql
SELECT memid, telephone
FROM cd.members
WHERE telephone ~ '[()]'
ORDER BY memid;
```

###### Question 28: Count members by the first letter of their surname

Count the number of members whose surnames begin with each letter. Sort the results alphabetically.

```sql
SELECT
    SUBSTR(surname, 1, 1) AS letter,
    COUNT(*) AS count
FROM cd.members
GROUP BY letter
ORDER BY letter;
```


### SQL CREATE TABLE Statements

The following SQL statements define the three tables in the `cd` schema, including their primary key and foreign key constraints.

#### Members Table

```sql
CREATE TABLE cd.members
(
    memid INTEGER NOT NULL,
    surname VARCHAR(200) NOT NULL,
    firstname VARCHAR(200) NOT NULL,
    address VARCHAR(300) NOT NULL,
    zipcode INTEGER NOT NULL,
    telephone VARCHAR(20) NOT NULL,
    recommendedby INTEGER,
    joindate TIMESTAMP NOT NULL,
    CONSTRAINT members_pk PRIMARY KEY (memid),
    CONSTRAINT fk_members_recommendedby
        FOREIGN KEY (recommendedby)
        REFERENCES cd.members(memid)
        ON DELETE SET NULL
);
```

#### Facilities Table

```sql
CREATE TABLE cd.facilities
(
    facid INTEGER NOT NULL,
    name VARCHAR(100) NOT NULL,
    membercost NUMERIC NOT NULL,
    guestcost NUMERIC NOT NULL,
    initialoutlay NUMERIC NOT NULL,
    monthlymaintenance NUMERIC NOT NULL,
    CONSTRAINT facilities_pk PRIMARY KEY (facid)
);
```

#### Bookings Table

```sql
CREATE TABLE cd.bookings
(
    bookid INTEGER NOT NULL,
    facid INTEGER NOT NULL,
    memid INTEGER NOT NULL,
    starttime TIMESTAMP NOT NULL,
    slots INTEGER NOT NULL,
    CONSTRAINT bookings_pk PRIMARY KEY (bookid),
    CONSTRAINT fk_bookings_facid
        FOREIGN KEY (facid)
        REFERENCES cd.facilities(facid),
    CONSTRAINT fk_bookings_memid
        FOREIGN KEY (memid)
        REFERENCES cd.members(memid)
);
```

## Validation

The table creation statements were executed successfully in PostgreSQL.

The following checks were performed:
- Verified that all three tables (`members`, `facilities`, and `bookings`) exist under the `cd` schema.
- Verified the column names and data types.
- Confirmed primary key and foreign key constraints.
- Confirmed the self-referencing relationship in the Members table.

All three tables were created and verified successfully.
