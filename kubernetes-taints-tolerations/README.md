
# Kubernetes Taints & Tolerations

## Why
Control pod scheduling.

## Taint Types
- NoSchedule
- PreferNoSchedule
- NoExecute

## Example
```yaml
kubectl taint nodes node1 dedicated=db:NoSchedule
```

## Use Cases
- GPU workloads
- Dedicated databases
- Compliance isolation

## Interview Questions
1. Difference between node selector and taints?
