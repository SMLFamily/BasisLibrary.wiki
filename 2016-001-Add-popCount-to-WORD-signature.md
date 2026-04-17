## Proposal 2016-001
### Add popCount to WORD signature

**Author:** John Reppy<br/>
**Last revised:** May 9, 2016<br/>
**Status:** proposed<br/>
**Discussion:** [issue #13](https://github.com/SMLFamily/BasisLibrary/issues/13)<br/>

***

#### Synopsis

```sml
signature WORD
```

This proposal adds the population-count operation to the `WORD` signature.

#### Interface

```sml
val popCount : word -> int
```

#### Description

* `popCount w`
<br/>
returns the number of `1` bits in the word `w`.

#### Rationale

This operation is useful for computing the Hamming distance between two words
and for implementing various data structures (*e.g.*, the
[Hash array mapped trie](https://en.wikipedia.org/wiki/Hash_array_mapped_trie)).
There are two reasons for making it part of the Basis Library:

  1. the straight-line implementation depends on the size of the word type.

  2. some architectures support the operation in hardware, which can be even faster than the
     the straight-line code.

### History

* [2026-04-17] Revised proposal that adds additional operations and changes the name
  of `popCount` to `countOnes` ([[2026-001 Additional Bitops for the WORD Signature]]).

* [2016-05-09] Original proposal
