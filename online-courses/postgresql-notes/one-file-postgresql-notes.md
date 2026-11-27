# Posgres

## Databases
Databases are used to store information.

We take data from a source, put the data inside a database and data will persist in memory or hard disk. We retrieve the data later on.

We need a `client` to connect to a `PostgreSQL database`. We can then work on the database.

The client can be any piece of software. It might be an API server, utility program that connects to a Postgres database and investigate some data in it or other types of clients.

When we connect a client to a database, we will write SQL.

## SQL
`SQL` is like a programming language. It tells our database some information we want to put inside, what we want to retrieve, update or delete. SQL is the number one way to interact with a Postgres database. SQL is separate from Postgres. SQL is supported by other databases like Oracle, MS SQL Server and MySQL.

## SQL Queries
We will write SQL to add data, read data, update data or delete data from our database.

## Four Challenges
- Writing efficient queries to retrieve information (most important and complicated) .
- Designing the schema or structure of the database.
- Understanding when to use advanced features.
- Managing the database in a production environment (ex. running backups or scaling).

## Database Design Process
We need to ask ourselves three quetions:
- What kind of thing are we storing? (ex. a list of cities)
- What properties does this thing have? (ex. each city has a name, country, population and area)
- What type of data does each of those properties contain? (ex. string and number)

We will create a table. (ex. table name is cities)

Table will have columns. (ex. name, country, population and area)

Each column should indicate the type of data it is going to store.

## Table
A table is a collection of records.

## Column
Each column records one property about a thing.

## Row
Each row will represent one object and will have one or more properties.

## Online Postgres Database
One tool for learning Postgres is `pg-sql.com`. The web app is the client and the Postgres database will give back a response from a query.

## Create A Table
Create a table with the name `cities`. Create four columns. Specify the type of data for each columns.
```
CREATE TABLE cities (
    name VARCHAR(50),
    country VARCHAR(50),
    population INTEGER,
    area INTEGER
);
```

## Keywords
We tell the database to do an action. Written in uppercase.

## Identifiers
The thing we want to act on. Written in lowercase.

## Column Data Types
`VARCHAR(50)` is a variable length character. Text. String more than 50 characters will be an error.
`INTEGER` is a number without a decimal. Range is -2,147,483,647 to 2,147,483,647. A value higher than the range will be an error.