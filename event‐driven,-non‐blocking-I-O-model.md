
* Event-Driven Model:

* Node.js runs on a single-threaded event loop.
* Instead of waiting for operations to complete (like file reads, network requests), 
Node.js listens for events and executes corresponding callbacks when those events occur.
# Non-Blocking I/O:

* Node.js performs I/O operations asynchronously.
* While one operation is being processed, the CPU continues executing other tasks.
# Event Loop:

* The event loop is the mechanism that handles incoming events and their associated callbacks.
* It ensures that asynchronous tasks are completed without blocking the main thread.

``` java script
const http = require('http');
const fs = require('fs');

const PORT = 8080;

const server = http.createServer((req, res) => {
    console.log(`Received request for: ${req.url}`);

    if (req.url === '/file') {
        // Non-blocking file read
        fs.readFile('example.txt', 'utf-8', (err, data) => {
            if (err) {
                res.writeHead(500, { 'Content-Type': 'text/plain' });
                res.end('Internal Server Error');
                console.error('Error reading file:', err);
                return;
            }
            res.writeHead(200, { 'Content-Type': 'text/plain' });
            res.end(data);
        });
    } else {
        res.writeHead(200, { 'Content-Type': 'text/plain' });
        res.end('Hello, World!');
    }
});

// Start the server
server.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}/`);
});
```
## Event-Driven:

* http.createServer() listens for incoming HTTP requests.
* Events like 'data' or 'end' are triggered by requests.
## Non-Blocking I/O:

* fs.readFile() reads the file asynchronously.
* The callback is executed once the file read operation is complete.