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
|  |  |  |
|  |  |  |
|  |  |  |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| User ← SubjectTeacher, SupplyStaff, Student | All three roles inherit name, id, and their getters/setters from User. |
| SubjectTeacher — SupplyStaff | Subject teachers submit book requests to supply staff for processing. |
| SupplyStaff — Student | Supply staff issue borrowed books to students and process their returns. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.

The system uses six classes to manage book borrowing, returning and its inventory. Users can be Students,Teachers or The Supply staff. Teachers request books, staff manage the inventory, and students borrow books. Records keep track of borrowing transactions, while the Book class stores book information and availability.
