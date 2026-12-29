# Upgrading

## RabbitMQ per-priority delay queues

Delayed jobs in `RabbitMQHandler` now use per-priority delay queues (`queue_{queue}_{priority}_delay`) instead of a single shared `queue_{queue}_delay` queue.

- Jobs that are already waiting in the legacy `queue_{queue}_delay` queue will continue to drain and be delivered normally.
- Once the legacy `queue_{queue}_delay` queue is empty, you can safely delete it from the RabbitMQ broker.
