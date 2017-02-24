### Notes

  * F# has tail recursion, but it does not use trampolines, so mutually tail recursive calls might not work in Compiled mode, where they will in Interpreted mode. Inconsistent behavior is not good.
  * defuns only at root level of kl files and eval-kl?

### Potential Multiple-Solution file layout

```
Kl.sln
  Kl         Core Library
  Kl.Make    KL -> F# -> DLL Executable, IL merges Generated.dll with Kl.dll to get Shen.dll
  Kl.Tests   Unit tests for both

Shen.sln
  Shen.Repl        Command-line program that becomes Shen.exe
  Shen.TestSuite   Runs standard test suite
  Shen.Tests       Unit tests for generated DLL

Need a program/batch script to build Shen.dll and Shen.exe into a NuGet package
```

### FFI Ideas

```
type Value =
    | Num of decimal
    | Str of string
    ...
    | Obj of obj

(clr get System.DateTime.UtcNow)
(clr set System.Environment.CurrentDirectory "c:/wherever")
(clr invoke System.Environment.Exit 0)
(clr new System.Collections.Generic.List`1 System.String)
(clr using System.Collections.Generic. List`1 Dictionary`2)
(clr using System.String)
(clr new List`1 String)
(clr new Dictionary`2 String String)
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