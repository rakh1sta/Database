# Outline
1. [What is Database?](#database)
2. [DBMS (Database Management System)](#dbms-bolimi)
3. [Problems with File-Based Systems](#problem)
4. [Methods of Working with Databases ](#using-ways)
5. [Types of DBMS](#dbms-types)
6. [DBMS Architecture and Types](#dbms-architecture)
7.

# Database
A database is a collection of data. That may sound overly simplistic but it pretty much sums up what any database is.

## 1. Methods for Storing Data
Before we get into dedicated database management systems, let's look at some common methods for storing data.
### 1.1  Text File
Imagine we have a text file called Artists.csv, and that the contents look like this screenshot.

![Screenshot of a Notepad text file](https://www.quackit.com/pix/database/tutorial/what_is_a_database_csv_file.png)

Each row represents a different record. In this case, each row represents a different artist.

Technically, this is a database. It contains data that is structured in a way that's easy to retreive.

### 1.2 Spreadsheet
Another option would be to store the data in a spreadsheet using spreadsheet software (for example, Microsoft Excel).

![Screenshot of an Excel spreadsheet](https://www.quackit.com/pix/database/tutorial/what_is_a_database_excel_spreadsheet.png)

### 1.3 Database Software
A better option would be to store the data in a database table using specialized database software, such as Postgres, MongoDb and so on.

<a id="dbms-bolimi"></a>
## 2. DBMS (Database Management System)
DBMS (Database Management System) is a software system that manages, stores, and retrieves data efficiently in a structured format.

-   It allows users to create, update, and query databases efficiently.
-   Ensures data integrity, consistency, and security across multiple users and applications.
-   Reduces data redundancy and inconsistency through centralized control.
-   Supports concurrent data access, transaction management, and automatic backups

<a id="problem"></a>
## 3. Problems with Traditional File-Based Systems

Before the introduction of modern DBMS, data was managed using basic file systems on hard drives. While this approach allowed users to store, retrieve and update files as needed, it came with numerous challenges

-   ****Data Redundancy:**** Duplicate entries across files
-   ****Inconsistency:**** Conflicting or outdated information
-   ****Difficult Access:**** Manual file search required
-   ****Poor Security:**** No control over data access
-   ****Single-User Access:**** No support for collaboration
-   ****No Backup/Recovery:**** Data loss was often permanent

<a id="using-ways"></a>
## 4. Ways of using Database
There are two primary ways to interact with and manage a database (DB): **Programmatically** (using SQL code) and via a **User Interface** (GUI).

<a id="dbms-types"></a>
## 5. Types of DBMS
There are several types of Database Management Systems (DBMS), each tailored to different data structures, scalability requirements and application needs. The most common types are as follows:

### ****5.1. Relational Database Management System (RDBMS)****
-   It organizes data into tables (relations) composed of rows and columns.
-   Uses primary keys to uniquely identify rows and foreign keys to establish relationships between tables.
-   Queries are written in ****SQL (Structured Query Language)****, which allows for efficient data manipulation and retrieval.
    ****Examples:**** MySQL oracle, Microsoft SQL Server and Postgre SQL.

### ****5.2. NoSQL DBMS****

-   They are designed to handle large-scale data and provide high performance for scenarios where relational models might be restrictive.
-   They store data in various non-relational formats, such as key-value pairs, documents, graphs or columns.
-   These flexible data models enable rapid scaling and are well-suited for unstructured or semi-structured data.
    ****Examples****: MongoDB, Cassandra, DynamoDB and Redis.

### ****5.3. Object-Oriented DBMS (OODBMS)****

-   It integrates object-oriented programming concepts into the database environment, allowing data to be stored as objects.
-   Supports complex data types and relationships, making it ideal for applications requiring advanced data modeling and real-world simulations.
    ****Examples****: ObjectDB, db4o.

### ****5.4. Hierarchical Database****

-   Organizes data in a tree-like structure, where each record (node) has a single parent and have multiple children.
-   This model is similar to a file system with folders and subfolders.
-   It is efficient for storing data with a clear hierarchy, such as organizational charts or file directories.
-   Navigation is fast and predictable due to the fixed structure.
-   It lacks flexibility and difficult to restructure or handle complex many-to-many relationships.
    ****Example:**** IBM Information Management System (IMS).

### ****5.5. Network Database****

-   It uses a graph-like model to allow more complex relationships between entities.
-   Unlike the hierarchical model, it permits each child to have multiple parents, enabling many-to-many relationships.
-   Data is represented using records and sets, where sets define the relationships.
-   It is more flexible than the hierarchical model and better suited for applications with complex data linkages.
    ****Example:**** Integrated Data Store (IDS), TurboIMAGE.

### ****5.6. Cloud-Based Database****

-   They are hosted on cloud computing platforms like AWS, Azure or Google Cloud.
-   They offer on-demand scalability, high availability, automatic backups and remote accessibility.
-   These databases can be relational (SQL) or non-relational (NoSQL) and are maintained by cloud service providers, reducing administrative overhead.
-   They support modern application requirements, including distributed access and real-time analytics.
    ****Example:**** Amazon RDS (for SQL), MongoDB Atlas (for NoSQL), Google BigQuery.

<a id="dbms-architecture"></a>
## 5. DBMS Architecture
A DBMS architecture defines how users interact with the database to read, write, or update information. A well-designed architecture and schema (a blueprint detailing tables, fields and relationships) ensure data consistency, improve performance and keep data secure.
### Types of DBMS Architecture
There are several types of DBMS Architecture that we use according to the usage requirements.
-   1-Tier Architecture
-   2-Tier Architecture
-   3-Tier Architecture
-   N-Tier Architecture

**1-Tier Architecture -** the user works directly with the database on the same system. This means the client, server and database are all in one application. The user can open the application, interact with the data and perform tasks without needing a separate server or network connection. Everything from the user interface to the logic and data storage happens on the same device.
![DBMS-1-Tier-Architecture](https://media.geeksforgeeks.org/wp-content/uploads/20230509110722/DBMS-1-Tier-Architecture.webp)

| Advantage | Disadvantage|
|--|--|
| Simple Architecture | Limited with single user |
| No need additional hardware | Poor security
| Easy to implement | No centralized control
||Hard to share data

**2-Tier Architecture -**
The 2-tier architecture is similar to a basic [client-server model](https://www.geeksforgeeks.org/system-design/client-server-model/). The application at the client end directly communicates with the database on the server side. APIs like ODBC and JDBC are used for this interaction. The application on the client side establishes a connection with the server side to communicate with the DBMS.
![2_tier](https://media.geeksforgeeks.org/wp-content/uploads/20250108093805302915/2_tier.webp)


**3-Tier Architecture -**
there is another layer between the client and the server. The client does not directly communicate with the server. Instead, it interacts with an application server which further communicates with the database system and then the query processing and transaction management takes place. This intermediate layer acts as a medium for the exchange of partially processed data between the server and the client. This type of architecture is used in the case of large web applications.

![3_tier](https://media.geeksforgeeks.org/wp-content/uploads/20250108093901256398/3_tier.webp)

**N – Tier Architecture**
N tier architecture also referred to as distributor architecture, where n stands for the number of tiers. The difference between the 3 tier and n tier is that there is more than one application server intermediating between the user interface layer and the database layer.
