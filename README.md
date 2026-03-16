# RevWorkForce – Human Resource Management System

This project is a **full-stack workforce management system** developed collaboratively as part of a team project.

🔗 **Official Collaborative Repository**
https://github.com/nenishkanth/P2---RevWorkForce

The repository above contains the complete project source code, commit history, and collaboration details.

---

## My Contribution

I contributed to the **Manager Dashboard and Manager & Team Management Module**, which enables managers to monitor and manage employees who report to them.

### Purpose of the Module

The **Manager & Team Management Module** allows managers to supervise team activities and track employee progress within the organization.

Managers can:

• View team members assigned to them
• Monitor employee leave requests
• Review employee performance
• Track employee goals and progress
• Provide feedback and evaluations

This module improves **team coordination, transparency, and performance monitoring** within the organization.

---

## Technology Stack

### Backend

* Java
* Spring Boot
* Spring MVC
* Spring Data JPA
* Hibernate

### Frontend

* HTML
* CSS
* JavaScript
* Thymeleaf

### Database

* MySQL

### Build Tool

* Maven

### Architecture

MVC Architecture
Controller → Service → Repository → Database

---

## Module Architecture

The Manager module follows a layered MVC architecture.

### Controller Layer

Handles HTTP requests from the Manager Dashboard.

Examples:

* ManagerController
* ManagerLeaveController
* ManagerViewController

Responsibilities:

* Receive manager requests
* Call service layer
* Return responses to the UI

### Service Layer

Contains the business logic.

Key services used:

* EmployeeService
* LeaveService
* GoalService
* DashboardService
* AnalyticsService
* NotificationService

Responsibilities:

* Process business rules
* Manage employee data
* Handle performance evaluations

### Repository Layer

Handles database operations.

Examples:

* EmployeeRepository
* LeaveRepository
* GoalRepository
* PerformanceReviewRepository

Responsibilities:

* Retrieve team members
* Store performance reviews
* Update leave request status

### Database

Important tables used:

* employee
* leave
* goal
* performance_review
* notification
* announcement

These tables store employee, team, and management data.

---

## Manager Module Workflow

1. **Manager Login**
   The manager logs into the system through the authentication module.

2. **Manager Dashboard**
   The dashboard displays team statistics such as team size, pending leave requests, and performance reviews.

3. **View Team Members**
   The system retrieves employees assigned to the manager using the employee repository.

4. **Leave Management**
   Managers can approve or reject employee leave requests.

5. **Performance Evaluation**
   Managers evaluate employee performance by providing ratings and feedback.

6. **Notifications**
   Employees receive notifications regarding leave decisions and performance reviews.

---

## Example Controller

```java
@RestController
@RequestMapping("/api/manager")
public class ManagerController {

    @Autowired
    private EmployeeService employeeService;

    @Autowired
    private DashboardService dashboardService;

    @GetMapping("/dashboard")
    public ManagerDashboardResponse getDashboard() {
        return dashboardService.getManagerDashboard();
    }
}
```

This controller receives requests from the **Manager Dashboard** and interacts with the service layer to retrieve the required data.

---

## Summary

The **Manager & Team Management Module** enables managers to effectively supervise employees, manage leave approvals, track performance reviews, and monitor team progress. The module is implemented using a **Spring Boot MVC architecture** with a structured backend and a Thymeleaf-based frontend interface.
