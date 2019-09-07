The ```boxchangebasis``` algorithm takes input two arrays of positive integers (ranks) and returns two matrices (change of basis matrices). Since it's used all the time, it's a good idea to precompute its values on the arrays we will be using and then load the results instead of redoing the computations. This is called a lookup table.

First we need to know what the input arrays look like. In general they are ordered arrays with entries 1,2,4 but creating a lookup table using all those arrays with length up to L would result in running out of memory for larger L. Instead, we only care about the arrays that come up when computing the additive and multiplicative structure. The additive structure only needs length 1 arrays 1,2,4 so that's very easy to implement. The multiplicative structure needs arrays of arbitrary length but they all look like [?,4,....,4] or [4,...,4,?] where ?=1,2,4 (the reason for this is that when performing ```rankmult```, 4 always wins eg ```rankmult([2,2],4)=[4,4,4,4])```. So instead of storing ALL arrays with entries 1,2,4 and length L (3^L options) we only have to store the first and last entries (9 options). If we allow L to vary, we also have to store that.

So here's how it works

To implement a lookup table for this function that supports arrays of length L and maximum entry N we need a bijection f:{1,...,N<sup>L</sup>}&rarr; {1,...,N}<sup>L</sup> with inverse g. The map f converts our "linear index" to the "array index" and g does the opposite. 

So now, for any two linear indices ```i,j```, we get the two corresponding arrays ```f(i),f(j)```. Applying ```boxchangebasis``` returns two matrices ```M,N``` and we record this computation in a cell as

```Data(i,j)={M,N}```

To access the data, given two arrays ```A,B``` we just use

```Data(g(A),g(B))```

Since computing the data is only done once, we can afford f to be a bit slow. On the other hand, as this precomputed data is accessed constantly, g must be optimized for speed. So we need to pick our bijection carefully.

For example, if we use a lexicographic ordering for our bijection, then given an array ```A```, to get ```g(A)``` we need to find where ```A``` is located in that ordering, which can be quite slow.  

This ```g``` is called a perfect hashing function and there are various algorithms creating them. We have used our own extremely simple algorithm based on the uniqueness of prime factorization: If ```primelist``` is the array of the first L primes then

```g(A)=prod(primelist^.A)```

In math terms, g raises the i-th prime to the i-th entry of A and then multiplies. For example, [1,2,0] corresponds to 2&ast;9=18.

Inverting ```g``` involves prime factorization, but we can actually sidestep this problem by saving our data as

```Data(g(i),g(j))={M,N}```

In this way, both writing and accessing data are very fast. There is one caveat: The integers produced by g can get very large very easily and the Data cell will be correspondingly large in dimensions. This is a huge problem for MATLAB as it does not allow ```sparse``` types for cells, so even though most of the cell ```Data``` has empty entries, it still consumes a lot of memory. So the idea is to have an intermediary ```sparse``` array that itself serves as the lookup table for the inverse of g:

```primeToLinear(g(i))=i```

and save our data as

```Data(i,j)={M,N}```

To access we just run

```Data(primeToLinear(g(i)),primeToLinear(g(j)))```

In the end this is quite fast, but there's bound to be a less roundabout way of forming the lookup table that's perhaps even faster. Let me know if you have any ideas.