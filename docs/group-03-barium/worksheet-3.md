# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

Note: Please check docs for the diagram
---

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| User | General term for any personnel/student | Simplify the processes and variable management of the system |
| Student | Primary receiver of books | To represent the students that should receive books |
| SubjectTeacher | Requester of books from supply | Represents the teacher users of the system who need books to send to students |
| Book | Books in supply or in circulation | Is the main object being manipulated, added or subtracted from total supply |
| SupplyStaff | Main handler of supply of books | Acts as the manager of the supply; needed to keep proper track of supply |
| BookSupply | Source of all books | Supply to be modified and updates when transfers are made |
| Record | Borrowing record | To keep track of who borrowed books.  |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| User ← SubjectTeacher, SupplyStaff, Student | All three roles inherit the name, ID, and corresponding getters and setters from the User class. |
| SubjectTeacher — SupplyStaff | Subject teachers send book requests to supply staff for processing |
| SupplyStaff — Student | Supply staff distribute borrowed books to students and handle returned books. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

The system uses six classes to manage book borrowing, returning and its inventory. Users can be Students,Teachers or The Supply staff. Teachers request books, staff manage the inventory, and students borrow books. Records keep track of borrowing transactions, while the Book class stores book information and availability.
