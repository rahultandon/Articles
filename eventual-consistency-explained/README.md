
# Eventual Consistency Explained

## Definition
All replicas converge to the same value over time.

## CAP Theorem
Consistency, Availability, Partition Tolerance.

## Examples
- DynamoDB
- Cassandra
- Shopping carts

## Conflict Resolution
- Last write wins
- Vector clocks
- CRDTs

## Tradeoffs
Higher availability at the cost of temporary stale reads.

## Interview Questions
1. Difference between strong and eventual consistency?
2. How are conflicts resolved?
