## How do I point FWR to a remote Faktory server?

You can point FWR to a custom Faktory location via the FAKTORY_PROVIDER/FAKTORY_URL environment variable pair.
There is no way to customize the location via Ruby, by design.  Here's an example URL for a Faktory server that requires both TLS and password authentication.

```
tcp+tls://:somepassword@faktory.example.com:7419
```