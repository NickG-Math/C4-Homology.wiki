## Chains Indexing

We only use chain complexes with decreasing differentials and nonnegative indices i.e. from C<sub>0</sub> to C<sub>k</sub> and C<sub>-1</sub>=C<sub>k+1</sub>=0. If we have a cochain complex or a complex indexed on negative integers, we need to reindex them first.

## MATLAB Indexing

We store chain complexes and the corresponding ranks in ```cell``` types. Cells are arrays that can store arbitrary data, including matrices or other cells. However just like matrices must always be indexed on *positive* integers. That means that we usually have to change the "math index" to to the "MATLAB index". For example, the first differential in a chain complex is usually d_0; this would be stored in ```D{1}``` of our cell ```D```. This is an important point to keep in mind when perusing the code. 

## First Differential

The first differential D{1}:C_0->0 is always trivial so for convenience, we store it as an empty matrix (otherwise we would have to store it as a zero matrix of the correction dimension!). The first rank, rank{1}=rank(C_0) is *not* 0 so we need to store it correctly. 

## The complex 0->Z<sup>?</sup>->0

For this complex we could store both differentials as empty matrices, but then we would not be able to tell whether the middle group Z<sup>?</sup> is actually a Z or 0 or Z<sup>2</sup> etc. So in this very specific case we store the first differential as ```D{1}=zeros(1,?)```

##  Last Differential+1

The last differential+1 D{k+2}:0->C<sub>k</sub> is not usually stored, which can create some problems when calling homology as ```Homology(D{i+1},D{i})``` since if ```i=k+1``` the first term is not defined. So we need to be slightly careful with this.