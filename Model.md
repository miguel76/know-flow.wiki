
```haskell
data Flow = Action function |
            Operation Op Flow |
            Cascade Flow function |
            ForEach Flow |
            Parallel Flow Flow ... Flow
data Op = Join rightPattern | Filter expression
```