There are several techniques to make concurrent processing with NoFlo Assembly faster and safer.

## Scoping

Long-running graphs serving multiple requests/jobs work faster than firing one-off graphs to handle a single job due to zero restart time. However, if no measures are taken, concurrent jobs may interfere within the same graph and the results are messed.

NoFlo provides IP scoping mechanism to avoid such collisions. All IPs with the same value of `scope` property are isolated from all other IPs with a different `scope` value. The only exception is Initial IPs (IIPs) which are visible in all scopes at the same time because they usually represent initial configuration/startup data.

### Creating a scope

The most common way to use scopes is to create scoped IPs when the request/job enters the application. For example, if we have a source component in the beginning of an assembly line that receives incoming HTTP requests, it could create an isolated request like this:

```javascript
import { IP } from 'noflo';

// ...
app.get('/foo', (req, res) => {
  const id = uuid.v4(); // generate unique id
  const msg = {
    errors: [],
    id,
    req,
  };
  const ip = new IP('data', msg, { scope: id });
  output.sendDone(ip);
});
```

### Getting scoped data

After you have assigned a scope to an IP (or multiple IPs), NoFlo Process API takes care of isolating scoped IPs from non-matching scope. So most of the components down the line don't need to care about scope handling, they just read the data normally, e.g.:

```javascript
const msg = input.getData('in'); // getting assembly message
const config = input.getData('config'); // getting config from IIP
// Do whatever is needed to msg
output.sendDone(msg);
```

#### Accessing an IP scope

If you need to change an IP scope or at least just access it, it can be done using `input.get()` to get an IP object.

```javascript
const ip = input.get('in');
// let's add prefix to the scope
ip.scope = `foo_${ip.scope}`;
// then send it
output.sendDone(ip);
```

#### Cross-scope processing

By default IPs from different scopes are not visible to the same `process` function instance. A workaround for this scope isolation mechanism can be made using the following technique:

```javascript
(input, output) => {
  const port = input.port.name; // The port the IP has just arrived to
  const ip = input.get(port);
  // Now given the ip, port and ip.scope we can do buffering and/or processing of generic kind
}
```