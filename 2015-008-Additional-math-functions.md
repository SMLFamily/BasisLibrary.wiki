## Proposal 2015-008
### Additional math functions

**Author:** Andreas Rossberg<br/>
**Last revised:** August 16, 2015<br/>
**Status:** proposed<br/>
**Discussion:** [issue #9](https://github.com/SMLFamily/BasisLibrary/issues/9)<br/>

***

#### Synopsis

```sml
signature MATH =
  sig
    ...
    val asinh : real -> real
    val acosh : real -> real
    val atanh : real -> real
  end

structure Math : MATH
```

#### Description

* `asinh x`<br/>
* `acosh x`<br/>
* `atanh x`<br/>
The inverse functions of the respective hyperbolic functions `sinh`, `cosh` and `tanh`.


#### Rationale

These are fairly standard in contemporary language's math libraries.

#### Impact

The addition of these functions should not affect existing programs.

***

### History

* [2015-08-16] Proposed

***
