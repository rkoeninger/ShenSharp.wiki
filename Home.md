### Notes

  * F# has tail recursion, but it does not use trampolines, so mutually tail recursive calls might not work in Compiled mode, where they will in Interpreted mode. Inconsistent behavior is not good.
  * defuns only at root level of kl files and eval-kl?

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