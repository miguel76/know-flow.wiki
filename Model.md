
```haskell
data Flow = Action function |
            Operation QueryOp Flow |
            Cascade Flow function |
            ForEach Flow |
            Parallel Flow Flow ... Flow
```