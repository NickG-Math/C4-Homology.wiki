The ```boxchangebasis``` algorithm takes input two arrays with entries powers of 2 (ranks) and returns two matrices (change of basis matrices). Since it's called all the time for box products, it's a good idea to precompute its values on the arrays we will be using and then load the results instead of redoing the computations. The precomputed values are stored in a lookup table.

First we need to know what the input arrays look like. In general (in the C4 case) they are ordered arrays with entries 1,2,4 but creating a lookup table using all those arrays for a given length L would result in running out of memory for large enough L. Instead, we only care about the arrays that come up when computing the additive and multiplicative structure. The additive structure only needs length 1 arrays 1,2,4 so that's very easy to implement. The multiplicative structure needs arrays of arbitrary length but they all look like [?,4,....,4] or [4,...,4,?] where ?=1,2,4 (the reason for this is that when performing ```rankmult```, 4 always wins eg ```rankmult([2,2],4)=[4,4,4,4]```). So instead of storing ALL arrays with entries 1,2,4 and length L (3^L options) we only have to store the first and last entries (3^2 options). If we allow L to vary, we also have to store that.

So here's how it works: We have a function f that enumerates our arrays, taking a linear index ```i``` to the i-th array. Given two linear indices ```i,j``` get the two corresponding arrays ```f(i),f(j)``` and apply ```boxchangebasis```. This returns two matrices ```M,N``` and we record this computation in a variable ```Data``` as

```Data(i,j)={M,N}```

To access the data, we would need to use the inverse g=f<sup>-1</sup> of f and then given arrays ```A,B``` the corresponding ```M,N``` are recovered by

```Data(g(A),g(B))```

but that's not very convenient (g=f<sup>-1</sup> may be slow). 

Instead, we can we can consider the function h that takes an array and returns the first and last indices and its length. These parameters uniquely determine the arrays we are using i.e. h is an injection. So we can store our data as

```Data(h(f(i)),h(f(j))={M,N}```

and access them as

```Data(h(A),h(B))```

This works extremely quickly as h performs no computations. We can also afford the enumerating function f to be slow since it's only used once to set up the ```Data``` variable; after that we only need to access the values of ```Data```.


See [The Lookup Table and Data Types](The-Lookup-Table-and-Data-Types) for some interesting consequences of using different data types to store the lookup table.