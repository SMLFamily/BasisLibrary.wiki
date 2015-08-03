```sml
signature MONO_VECTOR
```

We propose three new functions for the `MONO_VECTOR` signature to track the changes
to the `Vector` structure.

This page is part of proposal [[2015-003 | 2015-003 Additional operations on sequences]].

***

#### Synopsis
```sml
val toList  : vector -> elem list

val append  : vector * elem -> vector
val prepend : elem * vector -> vector
```

#### Description

* `toList vec`
<br/>
returns the list of the elements of the vector `vec`.
Will raise the `Size` exception if the resulting vector would exceed `maxLen` elements.

* `append (vec, x)`
<br/>
returns the vector formed by adding the element `x` to the end of the vector `vec`.
Will raise the `Size` exception if the resulting vector would exceed `maxLen` elements.

* `prepend (x, vec)`
<br/>
returns the vector formed by adding the element `x` to the beginning of the vector `vec`.
Will raise the `Size` exception if the resulting vector would exceed `maxLen` elements.

***

## Feedback

Feedback about the `MONO_VECTOR` signature should be added here.
