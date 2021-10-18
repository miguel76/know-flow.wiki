
```haskell
Flow a = Action f:()->a | Operation QueryOp (Flow a) | Cascade (Flow b) f:(b)->a
```