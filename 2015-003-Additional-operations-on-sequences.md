## 2015-003
### Additional operations on sequences

**Author:** John Reppy<br/>
**Last revised:** October 24, 2015<br/>
**Status:** proposed<br/>
**Discussion:** [issue #3](https://github.com/SMLFamily/BasisLibrary/issues/3)<br/>

***

This proposal includes the addition of additional operations on the various sequence types provided by the SML Basis Library.
They cover common cases that were omitted in the original version of the Basis Library.
We put each module on its own page, but the collection of pages is meant to be considered as a single proposal.

* [[ structure Option : OPTION |2015-003a Option]]
* [[ structure List : LIST |2015-003b List]]
* [[ structure ListPair : LIST_PAIR |2015-003c ListPair]]
* [[ signature STRING |2015-003d STRING]]
* [[ structure Vector : VECTOR | 2015-003e Vector]]
* [[ signature MONO_VECTOR | 2015-003f MONO_VECTOR]]
* [[ structure Array : ARRAY | 2015-003g Array]]
* [[ signature MONO_ARRAY | 2015-003h MONO_ARRAY]]
* [[ signature TEXT | 2015-003i TEXT]]

#### Impact

This propsal adds new variables to existing basis modules.  Most code should be unaffected,
but there are a few uncommon situations where existing code will break.  These situations
include

* code that opens an extended structure in a context where the new identifiers are already
  bound.  For example
  ```sml
    fun fold x = x
    open Option
    val y = map fold (SOME 1)
  ```

* code that includes an extended signature in a context where the new identifiers are already
  bound.  For example
  ```sml
    sig
      val fold : 'a -> 'a
      include OPTION
    end
  ```

* structures that match the old signature, but do not inlcude an implementation of the new
  operations.

#### Rationale

This proposal adds various useful utility functions to the various sequence types in
the Basis Library.  Each module has a more detailed discussion of the rationale.

### History

* [2015-10-27] Added `find` and `findi` to the `ListPair` extensions (as suggested by
  [Andreas Rossberg](https://github.com/rossberg)).
* [2015-10-24] Added `mapUnzip` and `mapUnzipi` to the `ListPair` extensions.
* [2015-08-12] Various tweaks to the format of the proposal and added impact and rationale
  sections.
* [2015-08-03] Proposed

***
