## Short Term

- ```transferdifferential``` and ```rankmult``` do not use preallocation or vectorization. The problem is that these require some extra precomputations and it turns out that the performance penalty incurred is more than the speed advantage gained by preallocation and vectorization. Or so I think, there might be a better way to do it. Ultimately the code here could be improved.

- ```invres``` is also not preallocated and not vectorized, but in this case it's straightforward to do both. However it's called so so rarely that it does not really matter.

- Same with ```Rankconstructor``` but this is only called once to write ```Data``` so it's not a problem at all.

## Longer Term

- Investigate sparse matrices more thoroughly.

- Investigate GPU compute more thoroughly.

## Maybe never

- Port to C++ 