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
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 7 | | |
| 8 | | |
| 9 | | |
| 10 | | |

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
| 3 |SubjectTeacher |teacher who checks book counts and requests books |
| 4 |SupplyStaff |supply staff who manage book stock and log borrow records |
| 5 |BorrowRecord |record of borrowed, claimed, and returned books |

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

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
