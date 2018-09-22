Here we demonstrate some syntax of Menhera Language:

## Let expression

```
let a = 3 in
a + 5
```

We define a variable `a` to be integer `3` and continue the calculation in the expression `a + 5`. The result will be `8`. Here we have omitted the type declaration of `a` which is a `int`. If we want to declare the type explicitly, we can do

```
let a: int = 3 in
a + 5
```

This is exactly the same as the previous demo