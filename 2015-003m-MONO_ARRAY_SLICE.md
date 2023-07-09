```sml
signature MONO_ARRAY_SLICE
```

We propose two new functions for the `MONO_ARRAY` signature to track the changes made
to the `ArraySlice` module.

This page is part of proposal [[2015-003 | 2015-003 Additional operations on sequences]].

***

#### Synopsis
```sml
val toList     : slice -> elem list
val toVector   : slice -> vector
```

#### Description

* `toList arr`
<br/>
returns the list of the elements of the array `arr`.

* `toVector vec`
<br/>
returns a vector of the elements of the array `arr`.

#### Discussion

The `toVector` function is the same as the existing `vector` function, but it
follows the `toType`/`fromType` naming convention.

#### Rationale

The `toList` operation complements the existing `fromList` and can be implemented more
efficiently than by using `List.tabulate`.
These additions track the changes to the `ArraySlice` structure.
