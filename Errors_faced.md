``` java script
When a client sends a request with a JSON body (e.g., in a POST or PUT request), Express does not automatically parse the JSON data. This middleware enables automatic parsing, so the request body is available in req.body.
Without express.json()
If you don’t use express.json(), req.body will be undefined when receiving JSON data.

```
* The error "bind message supplies 5 parameters, but prepared statement requires 6" means that your SQL query expects 6 values, but you are only providing 5 values.
* Error adding employee: error: INSERT has more expressions than target columns
* The error "null value in column 'password' of relation 'employees' violates not-null constraint" means that the password column requires a value (due to the NOT NULL constraint), but you're trying to insert a NULL value.
* Error adding employee: error: INSERT has more target columns than expressions