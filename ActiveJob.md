faktory_worker_ruby 0.8 supports ActiveJob, here's how to use it.

## 1. Install it

```ruby
# Gemfile
gem 'faktory_worker_ruby'
```

```ruby
# config/application.rb
config.active_job.queue_adapter = :faktory
```

## 2. Define your ActiveJobs:

```ruby
class SomeJob < ApplicationJob
  faktory_options retry: 5
  queue_as :default

  def perform(name)
    puts "Hello, #{name}"
  end
end
```

Note you can use `faktory_options` to add any custom job options to control various Faktory features.

## 3. Create a few jobs

```
$ bundle exec rails c
> SomeJob.perform_later("World")
```

## 4. Start a Worker

```
$ bundle exec faktory_worker
```

The worker process should perform that job and print out "Hello, World".  You've now got Faktory on Rails!
