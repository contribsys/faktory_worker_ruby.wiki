Faktory's MUTATE API allows you to scan the sorted sets within Redis (retries, scheduled, dead) and take action (delete, enqueue, kill) on entries.

```ruby
require 'faktory/mutate'

cl = Faktory::Client.new
cl.discard(Faktory::RETRIES) do |filter|
  filter.with_type("QuickBooksSyncJob")
  filter.matching("*uid:12345*"))
end
```