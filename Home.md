faktory_worker_ruby (aka FWR) is a similar package to Sidekiq: it provides a multi-threaded process which executes background jobs fetched from the Faktory job server.

* [[ActiveJob]]
* [[Error Handling]]
* [[Middleware]]

This wiki is still small, you are welcome to add content as you learn and discover solutions to your problems.

## Configuration

### Faktory Location

You can point FWR to a custom Faktory location via the FAKTORY_PROVIDER/FAKTORY_URL environment variable pair.
There is no way to customize the location via Ruby, by design.  Here's an example URL for a Faktory server that requires both TLS and password authentication.

```
tcp+tls://:somepassword@faktory.example.com:7419
```