
# What Happens When Kafka Goes Down?

## Overview
Kafka is designed for fault tolerance through replication and leader election.

## Architecture
Producer -> Broker Leader -> Followers -> Consumers

## Failure Scenarios
### Broker Failure
- Leader becomes unavailable
- Controller elects new leader
- Producers retry

### Network Partition
- ISR shrinks
- Availability vs consistency tradeoffs

### Disk Full
- Writes stop
- Monitoring and alerting required

## Recovery Strategies
- Replication factor >=3
- min.insync.replicas
- Rack awareness

## Production Lessons
- Monitor lag
- Capacity planning
- Chaos testing

## Interview Questions
1. What happens when a broker dies?
2. How does leader election work?
3. What is ISR?
