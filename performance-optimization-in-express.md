``` java script

app.use(morgan("dev"));
### Only use the middleware you need, and apply it selectively.
// ✅ Better: apply only to debugging routes
app.use("/debug", morgan("dev"));
```

### Reduces response payload size.
``` java script
import compression from "compression";
app.use(compression());

🔹 What it does

When Express sends JSON/HTML/CSS/JS responses, by default they’re plain text (uncompressed).

With compression middleware, responses are compressed (usually GZIP).

Example:

A 100 KB JSON response → becomes ~15 KB when compressed.

🔹 Why it’s useful in your app

In your project management application, when fetching:

Large project details (with employees + technologies + reporting structure).

Multiple API responses in dashboards.

Compression reduces payload size, so clients (React frontend) receive responses faster.

Saves bandwidth between Nginx ↔ Client.

⚠️ Note: Nginx can also handle GZIP at reverse-proxy level (often preferred in production). But having Express compression ensures even if Nginx doesn’t apply it, responses are optimized.
```
### Limit Payload Size
**Prevent large payload DoS attacks and reduce parsing time.**
``` java script
app.use(express.json({ limit: "10kb" })); 

What it does

Restricts the maximum size of JSON request bodies.

If a request body exceeds 10 KB → Express rejects it with an error (e.g., 413 Payload Too Large).

🔹 Why it’s useful in your app

Prevents DoS (Denial of Service) attacks where a malicious user sends a huge JSON payload (MBs/GBs) to crash your server.

Protects memory & CPU since parsing large bodies consumes resources.

Practical Example:

Suppose HR uploads employee info → JSON should only be a few KB.

No need to allow 5 MB JSON uploads (better handle files separately via S3/Blob storage).

```
``` java script
4. Efficient Database Queries

Since you’re using PostgreSQL without ORM, always:

Use indexes on frequently queried columns.

Use LIMIT for pagination instead of fetching everything.

Optimize SQL queries (EXPLAIN ANALYZE).

Use connection pooling (pg.Pool) instead of creating new connections.
```
```java script
5. Caching

In-memory caching for frequent responses using node-cache or lru-cache.

Distributed cache with Redis for scalability across microservices.



import NodeCache from "node-cache";
const cache = new NodeCache({ stdTTL: 60 }); // 60 sec cache

app.get("/projects", (req, res) => {
  const cached = cache.get("projects");
  if (cached) return res.json(cached);

  // fetch from DB...
  cache.set("projects", data);
  res.json(data);
});

```
```java script
6. Asynchronous & Non-blocking Code

Always use async/await or Promises for DB calls & I/O.

Never block the event loop with CPU-heavy tasks.

Offload CPU-intensive tasks (e.g., PDF generation, image processing) to worker threads or message queues (RabbitMQ, Kafka).
```
