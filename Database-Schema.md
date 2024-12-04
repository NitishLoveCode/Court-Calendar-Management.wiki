# Database Schema  

### User Table  
| Field          | Type         | Description              |  
|----------------|--------------|--------------------------|  
| id             | UUID         | Unique identifier.       |  
| username       | VARCHAR(50)  | Unique username.         |  
| password       | VARCHAR(255) | Encrypted password.      |  
| role           | ENUM         | User role (Admin, Judge, Lawyer, User). |  

### Case Table  
| Field          | Type         | Description              |  
|----------------|--------------|--------------------------|  
| id             | UUID         | Unique identifier.       |  
| title          | VARCHAR(100) | Title of the case.       |  
| status         | ENUM         | Case status.             |  

---  

More tables and relationships can be found in the ER diagram.  
