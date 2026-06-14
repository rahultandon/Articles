
# Rolling Deployments Internals

## Goal
Deploy without downtime.

## Process
1. Create new pods
2. Wait for readiness
3. Terminate old pods

## Kubernetes Strategy
maxSurge
maxUnavailable

## Common Issues
- Long startup times
- Connection draining
- OOMKilled pods

## Interview Questions
1. What happens if a pod is processing requests during shutdown?
