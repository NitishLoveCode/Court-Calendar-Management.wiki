### Configure application properties:

Open src/main/resources/application.properties.
### Update the following

spring.datasource.url=jdbc:mysql://localhost:3306/court_calendar  
spring.datasource.username=YOUR_USERNAME  
spring.datasource.password=YOUR_PASSWORD  

### Build and run:
mvn clean install  
mvn spring-boot:run  

### Access the application:

Swagger UI: http://localhost:8080/swagger-ui.html



---

### **3. Features**  
**Content:**  
```markdown  
# Features  

The Court Calendar Management System includes:  

### User Management  
- User registration and login with JWT authentication.  
- Role-based access control.  

### Case Management  
- CRUD operations for cases.  
- Assign cases to judges and lawyers.  
- Update case status and progress.  

### Courtroom and Hearing Schedule Management  
- Add, update, and delete courtroom details.  
- Manage hearing schedules, including rescheduling and cancellations.  

### Notifications  
- Automated reminders for upcoming hearings.  
- Email or SMS alerts for case updates.  

### Reports and Analytics  
- Generate reports for case history and hearing schedules.  
- Analyze case outcomes and durations.  

---  

Explore [API Documentation](./API-Documentation) for more details.  



