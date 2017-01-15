### TODO

  * Lambdas should be applicable to zero args as when they are compiled, they will be Primitives which can be applied, and partially applied, to zero arguments

### Current Issues

```
(define member {A --> (list A) --> boolean}
    _ [] -> false
    X [X | _] -> true
    X [_ | Y] -> (member X Y))
```

### Position of tail calls in special forms

```
(and H H)
(or H H)
(if H T T)
(cond (H T) (H T))
(lambda _ T)
(freeze T)
(defun _ _ T)
(do H T)
(H H H H H)
(trap-error H T)
```