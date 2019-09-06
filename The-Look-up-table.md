The ```boxchangebasis``` algorithm takes input two arrays of positive integers (ranks) and returns two matrices (change of basis matrices). Since it's used all the time, it's a good idea to precompute its values on the arrays we will be using and then load the results instead of redoing the computations. This is called a lookup table.

To implement a lookup table for this function that supports arrays of length L and maximum entry N we need a bijection f:{1,...,N<sup>L</sup>}&rarr; {1,...,N}<sup>L</sup> with inverse g. The map f converts our "linear index" to the "array index" and g does the opposite. 

So now, given two linear indices ```i,j```, we get the two corresponding arrays ```f(i),f(j)``` and applying ```boxchangebasis``` returns the matrices ```M_i,M_j```. We can save the data into a cell as 

```Data(i,j)={M_i,M_j}```

To access the data, given two arrays ```A,B``` we just use

```Data(g(A),g(B))```

Since computing the data is only done once, we can afford f to be slow. On the other hand, as this precomputed data is accessed constantly, g must be optimized for speed. So we need to pick our bijection carefully.

For example, if we use a lexicographic ordering for our bijection, then given an array ```A```, to get ```g(A)``` we need to find where ```A``` is located in that ordering, which can be quite slow.  

This ```g``` is called a perfect hashing function and there are various algorithms creating them. We have used our own extremely simple algorithm based on prime factorization: If ```primelist``` is the array of the first L primes then

```g(A)=prod(primelist^.A)```

In math terms, g raises the i-th prime to the i-th entry of A and then multiplies. For example, [1,2,0] corresponds to 2&ast;9=18.


But there's another approach and that's through a perfect hashing function that is a bijection *starting* from arrays and landing in positive integers. Given such a function ```p``` we modify the previous approach as follows:

Given ```i``` create a matrix ```IndexConvert(i)=p(A_i)```. Now given ```i,j``` get the two matrices ```M_i,M_j``` and save the data into a cell as 

```Data(IndexConvert(i),IndexConvert(j))={A_


