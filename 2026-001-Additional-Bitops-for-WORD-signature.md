## Proposal 2026-001
### Additional Bitops for the WORD Signature

**Author:** John Reppy<br/>
**Last revised:** April 17, 2026<br/>
**Status:** proposed<br/>
**Discussion:** [issue #13](https://github.com/SMLFamily/BasisLibrary/issues/13)<br/>

***

This proposal is a revision of [[2016-001 Add popCount to WORD signature]], which
adds additional bit-manipulation operators and uses a uniform naming scheme.

#### Synopsis

```sml
signature WORD
```

This proposal adds additional bit-manipulation operations to the `WORD` signature.
It subsumes the previous proposal for adding the population-count operation (and
renames the function for consistency)

#### Interface

```sml
val rotateL : word * Word.word -> word
val rotateR : word * Word.word -> word

val countZeros : word -> int
val countOnes : word -> int

val countLeadingZeros : word -> int
val countLeadingOnes : word -> int

val countTrailingZeros : word -> int
val countTrailingOnes : word -> int

val isPowerOf2 : word -> bool
val ceilLog2 : word -> Word.word
```

#### Description

* `rotateL (w, n)`<br/>
rotates the word `w` left by `n` bit positions.
MLton provides this function with the name `rol`.

* `rotateR (w, n)`<br/>
rotates the word `w` right by `n` bit positions.
MLton provides this function with the name `ror`.

* `countZeros w`<br/>
returns the number of `0` bits in the word `w`.

* `countOnes w`<br/>
returns the number of `1` bits in the word `w`.  This function is also known
as the *population count* operation and is supported by most hardware.
The [[2016-001 Add popCount to WORD signature|previous proposal]] called this
operation `popCount`.

* `countLeadingZeros w`<br/>
returns the number of leading `0` bits in the word `w`.  If `w` is `0w0`, then
this function returns the word size.  This function is supported for non-zero
inputs by most hardware.

* `countLeadingOnes w`<br/>
returns the number of leading `1` bits in the word `w`.  If `w` is all ones,
then this function returns the word size.

* `countTrailingZeros w`<br/>
returns the number of trailing `0` bits in the word `w`.  If `w` is `0w0`, then
this function returns the word size.  This function is supported for non-zero
inputs by most hardware.

* `countTrailingOnes w`<br/>
returns the number of leading `1` bits in the word `w`.  If `w` is all ones,
then this function returns the word size.

* `isPowerOf2 w`<br/>
returns true if `w` has a single bit set (*i.e.*, it is a power of two).

* `ceilLog2 w`<br/>
returns $\lceil \log_2 w \rceil$; *i.e.*, the smallest $k$ such that $2^k \geq w$.

#### Rationale

These operations have various applications.  Their efficient implementation
requires code that is specialized to the word size.  Many processors provide
hardware support for these operations.

The names for these operations are chosen based on several criteria:

* Since these operations are likely to be used infrequently, the names should be
  descriptive (*e.g.*, `countTrailingZeros` vs. `ctz`).

* Names were chosen to be consistent with examples from other languages (we
  surveyed OCaml, Haskell, Java, C++, Rust, and Swift).

* Names were chosen to be consistent across the various operations, which is why
  the `popCount` name is changed to `countOnes`.

### History

* [2026-06-07] Fixed a minor formatting issue

* [2026-04-29] Modified the naming of additional operations

* [2026-04-17] Revised proposal with additional operations

* [2016-05-09] Original `popCount` proposal by John Reppy
    ([[2016-001 Add popCount to WORD signature]]).
