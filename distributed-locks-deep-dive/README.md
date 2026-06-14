
# Distributed Locks Deep Dive

## Problem
Prevent concurrent updates across multiple nodes.

## Approaches
- Redis Redlock
- ZooKeeper
- Database locks

## Failure Scenarios
- Clock drift
- Network partitions
- Lock expiration

## Best Practices
- Short TTLs
- Idempotency
- Fencing tokens

## Interview Questions
1. Why are distributed locks hard?
