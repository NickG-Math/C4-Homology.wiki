## Short Term

- ```transferdifferential``` and ```rankmult``` are the only functions that don't use preallocation or vectorization. The problem is that computing the sizes to be preallocated/vectorized incurs a performance penalty that is more than the speed advantage gained. Or so I think, there might be a better way to do it. Ultimately the code here could be improved.

## Longer Term

- Investigate sparse matrices more thoroughly.

- Investigate GPU-compute more thoroughly.

## Maybe never

- Port to C++ 