faktory_worker_ruby (aka FWR) is a similar package to Sidekiq: it provides a multi-threaded process which executes background jobs.

## Configuration

### Faktory Location

You can point FWR to a custom Faktory location via the FAKTORY_URL environment variable.
There is no way to customize the location via Ruby.  Here's an example URL for a Faktory server that requires both TLS and password authentication.

```
FAKTORY_PROVIDER=FAKTORY_URL FAKTORY_URL=tcp+tls://:somepassword@faktory.example.com:7419 bundle exec faktory-worker
```

