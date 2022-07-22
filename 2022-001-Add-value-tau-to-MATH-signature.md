## Proposal 2022-001
### Add value tau to MATH signature

**Author:** Phil Clayton<br/>
**Last revised:** July 22, 2022<br/>
**Status:** proposed<br/>
**Discussion:** [issue #34](https://github.com/SMLFamily/BasisLibrary/issues/34)<br/>

***

#### Synopsis
```sml
signature MATH
```

This proposal adds a value for the circle constant &#x1D70F; to the MATH signature.

#### Interface

```sml
val tau : real
```

#### Description

* `val tau : real`<br/>
`tau` is the circle constant equal to `2.0 * pi`, representing one whole turn (in radians).

#### Discussion

The benefits of using the circle constant &#x1D70F; instead of &#x1D70B; are discussed at length in the [Tau Manifesto](https://tauday.com/tau-manifesto).
I find the arguments for &#x1D70F; compelling.
Already the constant `tau` has been added to various other programming languages ([Rust](https://doc.rust-lang.org/std/f64/consts/constant.TAU.html), [Python](https://docs.python.org/3/library/math.html#math.tau), [.NET](https://docs.microsoft.com/en-us/dotnet/api/system.math.tau)).

#### Impact

Adding this value will not affect existing code.

#### Rationale

The benefits of `tau` over `pi` will be available in SML.

***

### History

* [2022-07-11] Proposed

***