
```haskell
data Flow = Action f:()->() |
            Operation QueryOp Flow |
            Cascade Flow f:()->() |
            ForEach Flow |
            Parallel Flow Flow
```