* When a request is made to add an employee, the flow is:

* 1️⃣ Controller receives request → addEmployee()
* 2️⃣ Service applies business logic → EmployeeService.createEmployee()
* 3️⃣ Repository saves data in the database → EmployeeRepository.create()

* This ensures a clean, modular, and maintainable microservice architecture.