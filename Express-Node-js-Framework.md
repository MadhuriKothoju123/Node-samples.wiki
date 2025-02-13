
![image](https://github.com/user-attachments/assets/6d365b95-cf6e-4e30-9b1d-3396276201d8)


``` java script
const express = require("express");
const app = express();

const PORT = 3000;

// Define a simple route
app.get("/", (req, res) => {
  res.send("Hello, Express!");
});

// Start the server
app.listen(PORT, () => {
  console.log(`Server is running on http://localhost:${PORT}`);
});
```

# What is Node.js?
* Node.js is a runtime environment that allows you to run JavaScript on the server side.
* Built on Google Chrome's V8 JavaScript engine, Node.js provides core modules to handle:
* File systems.
* Networking.
* HTTP servers.
* Streams, buffers, and more.
# What is Express.js?
* Express.js is a web application framework built on top of Node.js.
* It simplifies server-side development by providing:
* A structured way to manage routes and middleware.
* Additional functionality like templating, session management, and more.

# Express.json

* When a client sends a request with a JSON body (e.g., in a POST or PUT request), Express does not automatically parse the JSON data. 
* This middleware enables automatic parsing, so the request body is available in req.body.

``` java script
app.use(express.json());// in-built
app.use(bodyParser.json()); // are we can use external library body parser
```
# Why Do We Need CORS?
* If your frontend (React/Vue/Angular) runs on http://localhost:3000 and your backend (Node.js/Express) runs on http://localhost:5000, the browser blocks API calls due to Same-Origin Policy.

``` java script
Access to fetch at 'http://localhost:5000/api/employees' from origin 'http://localhost:3000' has been blocked by CORS policy.
```
* Enable CORS in your backend.
* Frontend and Backend Are on Different Domains

* Example:
1 Frontend → https://example.com
2 Backend → https://api.example.com
``` java script
app.use(
  cors({
    origin: "https://example.com", // Allow only this domain
    methods: ["GET", "POST"], // Allow only specific methods
    allowedHeaders: ["Content-Type", "Authorization"], // Allow specific headers
  })
);
```