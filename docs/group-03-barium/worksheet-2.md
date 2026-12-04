# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 | Student | The person who borrows books from the Supply Office. |
| 2 | Supply Office Staff | The person responsible for managing and recording borrowed |
| 3 | Book | The physical learning material assigned to a student.|
| 4 | Student ID | The unique identification number of each student. |
| 5 | Book ID | The unique identification number assigned to each book. |
| 6 | Borrowing Record | Contains the details of a student's borrowed book. |
| 7 | Date Borrowed | Records the date when the student claimed the book. |
| 8 | School Year | Identifies the academic year when the book was borrowed. |
| 9 | Return Record | Contains information about the return of a borrowed book. |
| 10 | Book Status | Indicates whether a book is borrowed, returned, lost, or damaged. |

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 |Supply Staff|Stores|Book (list of books) |
| 2 |Subject Teacher|checks for count (of)|Book (List of books)|
| 3 |Subject Teacher|Request| Book|
| 4 |Student|Borrows|Book|
| 5 |Student|Fills out|Borrow record|
| 6 |Supply office|Records|Borrow record|
| 7 |Student|Claims|Book|
| 8 |Student|Returns|Book|

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 |Book |book item, its stock count, and its availability status|
| 2 |Student |student who requests, claims, borrows, and returns books |
| 3 |SubjectTeacher |teacher who requests books of a subject at a certain amount |
| 4 |SupplyStaff |supply staff who manage book stock and log borrow records |
| 5 |User |parent class of all users |
| 6 |Record |record of borrowed, claimed, and returned books |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** Book

**Purpose:**  
A Book class acts as the blueprint for creating and managing individual book objects in your system, defining the attributes each book holds (such as its ID, title, stock count, and availability status) and the actions it can perform (such as updating its stock when borrowed or returned).
#### Attributes

| Attribute | Description |
|---|---|
| Book ID | Assigned set of letters and numbers that identify the book.|
| Title | The title or name of the book. |
| Subject | The book's main topic, or subject |
| Stock Count | The amount of books that are in stock. |
| Availability Status | The status that states whether the book can currently be borrowed or not.|

#### Methods

| Method Name | What does it do? |
|---|---|
| get_book_id()| Lets the system check the book's ID code.|
| get_title()| Lets the system read the book's name.|
| get_stock_cnt()| Lets the system check how many copies are left.|
| get_avail_stat()| Lets the system check if the book is allowed to be borrowed right now.|
| set_title()| Lets the system update or change the book's name (for example, if staff need to fix a typo).|
| set_stock_cnt()| Lets the system update the inventory number, while checking to make sure the count never drops below zero.|
| set_avail_stat()| Lets staff manually change whether the book can be borrowed (like setting it to "Reserved" or "Unavailable").|
| is_id_valid()| Ensures that the ID follows the correct formal and is unique and appropriate.|
| show_info()| Shows the complete info, including all attributes.|

---

### Class No. 2

**Class Name:** Student

**Purpose:**  

The students is the main receiver of borrowed books, and is the one who is expected to keep the books in condition and return borrowed books at the scheduled time.

#### Attributes

| Attribute | Description |
|---|---|
| Name | Name of Student |
| ID | Student's Designated ID |
| Book_Borrowed | A list of all books being borrowed by the student |

#### Methods

| Method Name | What does it do? |
|---|---|
| get_name() | retrieves student name |
| set_name() | checks and validates inputted student name |
| get_ID() | retrieves student ID |
| set_ID() | validates student ID given |
| add_book() | adds a book to the student's own list of borrowed books |
| show_info() | shows student's organized attributes |

---

### Class No. 3

**Class Name:** SubjectTeacher

**Purpose:**  

Serves as the main requester for books of a certain topic and at a certain amount for the students. 

#### Attributes

| Attribute | Description |
|---|---|
| Name | Name of Subject Teacher |
| ID | Subject Teacher's Designated ID |
| Subject | Subject Teacher's Assigned Subject |


#### Methods

| Method Name | What does it do? |
|---|---|
| get_name() | retrieves teacher name |
| set_name() | checks and validates inputted teacher name |
| get_ID() | retrieves subject teacher ID |
| set_ID() | validates subject teacher ID given |
| get_subject() | retrieves teacher's assigned subject |
| set_subjects() | obtains, validates, and sets teacher's subject |
| request() | obtains list of available books in supply, then forwards a specific subject and amount of books to the supply staff |
| show_info() | returns organized list of info/attributes |

---

### Class No. 4

**Class Name:** SupplyStaff

**Purpose:**  

Serves as the manager of the school's book supply. Book requests and returns first go to the staff themself

#### Attributes

| Attribute | Description |
|---|---|
| Name | Name of Staff |
| ID | Staff's Designated ID |

#### Methods

| Method Name | What does it do? |
|---|---|
| get_name() | retrieves name |
| set_name() | checks and validates inputted name |
| get_ID() | retrieves ID |
| set_ID() | validates ID given |
| send_books() | input a name, subject, title, and amount. If found, that book's supply is reduced, and books are sent to the teacher or students for distribution. |
| return_books() | return books to the supply in bulk or in small amounts |
| update_books() | If book amount is altered in real life not from return or sending, then the supply is updated directly |
| show_info() | displays attributes in an organized manner |

---

### Class No. 5

**Class Name:** User

**Purpose:**  

Serves as parent class for SupplyStaff, SubjectTeacher, and Student.

#### Attributes

| Attribute | Description |
|---|---|
| Name | Name |
| ID | Designated ID |

#### Methods

| Method Name | What does it do? |
|---|---|
| get_name() | retrieves name |
| set_name() | checks and validates inputted name |
| get_ID() | retrieves ID |
| set_ID() | validates ID given |
| show_info() | returns data |

---

### Class No. 6

**Class Name:** Record

**Purpose:**  

Serves as a class that keeps track of borrowing records.

#### Attributes

| Attribute | Description |
|---|---|
| Name | Name |
| ID | Designated ID |
| Date Borrowed | Date Borrowed |

#### Methods

| Method Name | What does it do? |
|---|---|
| get_name() | retrieves name |
| set_name() | checks and validates inputted name |
| get_ID() | retrieves ID |
| set_ID() | validates ID given |
| get_date_brw() | retrieves date borrowed |
| set_date_brw() | checks and validates inputted date |



**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 | SupplyStaff | Association | Student | SupplyStaff processes book returns from students |
| 2 | SupplyStaff | Association | SubjectTeacher | SupplyStaff processes requests from SubjectTeachers |
| 3 | User | Inheritance | SupplyStaff | SupplyStaff inherits methods and attributes from User |
| 4 | User | Inheritance | SubjectTeacher | SubjectTeacher inherits methods and attributes from User |
| 5 | User | Inheritance | Student | Student inherits methods and attributes from User |
| 6 | Student | Aggregation | Book | Student has a book_borrowed list of Books |
| 7 | Record | Association | Book | Record keeps tracks of Books |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
