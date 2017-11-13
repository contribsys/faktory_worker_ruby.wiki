Middleware allows you to monitor, control or change jobs as they come from or go to Faktory.

### Client-side

A client middleware can add data elements to the job payload or conditionally stop the push of a job to Faktory:

```ruby
class MyClientHook
  def call(job, conn_pool)
    puts "Before push"
    result = yield
    puts "After push"
    result
  end
end
```

### Worker-side

A worker middleware wraps the execution of a job; you can set up context-specific variables, specially handle some error cases or many other possible use cases.

```
class MyWorkerHook
  def call(worker_instance, job)
    puts "Before work"
    yield
    puts "After work"
  end
end
```

Note in both cases the `job` variable is the job payload hash that will be converted into JSON before sending to Faktory.  Per the Faktory docs, any custom data elements **must** go in the `custom` hash.

## Full Example

Here's a full, real-world example.  Say your app requires the current_user global variable to be set, which is automatically done in Puma.  Here's how to propagate that user to all your Faktory jobs also!

```ruby
class PropagateCurrentUser
  def call(job, conn_pool)
    job['custom'] ||= {}
    job['custom']['user_id'] = current_user.id
    yield
  end
end

class RestoreCurrentUser
  def call(worker_instance, job)
    uid = job.dig('custom', 'user_id')
    current_user = User.find(uid) if uid
    yield
  end
end

Faktory.configure_client do |config|
  config.client_middleware do |chain|
    chain.add PropagateCurrentUser
  end
end

Faktory.configure_worker do |config|
  config.client_middleware do |chain|
    chain.add PropagateCurrentUser
  end
  config.worker_middleware do |chain|
    chain.add RestoreCurrentUser
  end
end
```
