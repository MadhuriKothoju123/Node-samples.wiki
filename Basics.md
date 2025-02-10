# dependencies ("dependencies")
* Use dependencies for anything required to run the app in production.
# devDependencies ("devDependencies")# 
1. Use devDependencies for tools used only during development or testing.
* nodemon → Automatically restarts the server during development.
* eslint → Linter for maintaining code quality.
* jest → Testing framework.
* typescript → Used for TypeScript support.



# to create tsconfig file 

``` java script
npx tsc --init   
```
# Type definition 
![image](https://github.com/user-attachments/assets/a7b5dbe6-2098-4617-b407-58298cb49e47)

![image](https://github.com/user-attachments/assets/20706158-6914-49a3-bf7f-a8c3f6b1a13e)

# 📌 When to Use .d.ts (Declaration Files)?
* Use .d.ts files when you need to:
* ✅ Declare global types without implementation
* ✅ Provide type definitions for JavaScript libraries
* ✅ Share type information across files without imports
* ✅ Expose types for an external package/module


# 📌 When to Use .ts Files?
* Use .ts files when you need to:
* ✅ Define and implement business logic
* ✅ Write services, controllers, or utility functions
* ✅ Store reusable TypeScript interfaces that require imports
* ✅ Write actual code (not just type definitions)

# .env
* Since Node.js doesn’t read .env files automatically, install dotenv to load environment variables.
* 1️⃣ You create a .env file with key-value pairs.
* 2️⃣ dotenv.config() reads the .env file.
* 3️⃣ process.env stores these values and makes them accessible in your code.
``` java script 
npm install dotenv

```

![image](https://github.com/user-attachments/assets/ad3581e8-39c3-4635-80e8-73b93fcd400f)

![image](https://github.com/user-attachments/assets/97776a74-5983-4a53-9014-aaba6d5f2d3b)


# Functions, closures and classes
* Functions are action based just they take the parameter data and do some action and return the data
* Closures and classes will maintain and hold the state, and encapsulate the variable/properties data

* Closures and classes both encapsulate state and behavior, but classes provide a structured,
 scalable way to organize complex logic—especially in large-scale applications like microservices.

* 🚀 In your Employee Project Management microservices, using classes is the best choice because:
* ✔ You have multiple instances of Employees, Projects, and Roles.
* ✔ You might need inheritance (e.g., Manager extends Employee).
* ✔ You want better maintainability and tooling support.

## When Should You Use Classes Instead of Closures?
* ✔ When you need multiple instances efficiently.
* ✔ When using inheritance or polymorphism (e.g., Admin extends Employee).
* ✔ When working with large-scale applications that need clear separation of logic.

## When Should You Use Closures Instead of Classes?
* ✔ When you need truly private variables (closures hide state better than TypeScript's private).
* ✔ When creating small, isolated utilities that don't need inheritance.
* ✔ When memory efficiency isn’t a concern (closures can consume more memory if not managed properly).

![image](https://github.com/user-attachments/assets/4d31318f-404c-4257-aafe-9df463e00686)

# Factory Functions

``` java script

function createEmployee(name: string, role?: string) {
  return {
    getName: () => name,
    getRole: () => role,
    getDetails: () => `${name} is a ${role}`,
  };
}

const emp2 = createEmployee("Alice", "Developer");
console.log(emp2.getDetails()); // Alice is a Developer

```

# To know the extensions in PostgreSQL
```SQL
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
SELECT * FROM pg_extension;

```


