# What is Hyper Thread?

Hyper Thread is simple, flexible thread pool library for Ruby.

## Why?

Hyper Thread is my exploration with native MRI Ruby threads. So, Hyper Thread is not targeting any other Ruby version, though it may or may not work on those variations. I've found simple ruby Threads and Fibers to be a decent answer to some of the concurrency you may want to achieve with Ruby.

Ruby also provides some decent implementations of threading primitives which can be used to do all sorts of things. In this case, a ruby gem I've written to explore them further.

So, that's what this is.

## What can you do with it?

Well, I've used it to do a variety of things this far. Like with any threading library, in general, you should have a basic understanding of how Threads ( and Fibers ) work under the hood for Ruby.

Hyper Thread provides a simple pooling API to manage threads and the work you may want to do with those threads.

### Producer & Consumer Example

This is an example of a common Producer and Consumer pattern.

#### Producer
The producer will create values, adding them to a queue.

#### Consumer
The consumer will consume the values off the queue.

```ruby
require 'hyper_thread'

pool = HyperThread.pool.new

# queue up 10 jobs
pool.qsync(count: 10) do
  puts "some work in a block to be consumed"
end

# spawn a thread in the pool that will consume
# the jobs in the queue forever
pool.async(forever: true) do
  pool.todo do |block|
    block.call
  end
end

# shutdown the pool after 3 seconds
sleep 3
pool.shutdown
```
The result will be `some work in a block to be consumed` printed to the screen 10 times after roughly 3 seconds.
