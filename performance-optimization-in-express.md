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
```
### Limit Payload Size
**Prevent large payload DoS attacks and reduce parsing time.**
``` java script
app.use(express.json({ limit: "10kb" })); 

```