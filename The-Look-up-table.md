The ```boxchangebasis``` algorithm takes input two arrays of positive integers (ranks) and returns two matrices (change of basis matrices). To implement a lookup table for this function  that can supports arrays of length L and maximum entry N we need a bijection f:{1,...,N<sup>L</sup>}&rarr; {1,...,N}<sup>L</sup>. This converts our "linear index" to the "array index" and vice-versa. 

So now, given two linear indices ```i,j```, we get the two corresponding arrays ```f(i),f(j)``` and from them the matrices ```M_i,M_j``` and save the data into a cell as 

```Data(i,j)={M_i,M_j}```

To access the data, given two arrays A,B we just use
```Data(f<sup>-1</sup>(A),f<sup>-1</sup>(B))```


But unless we have a good/fast way to recover ```i``` from ```A_i``` (i.e. the inverse of our bijection), accessing this data is very slow: each time we need to loop through ```Data``` until we find our two arrays and then we can get the matrices.

This becomes an even bigger problem if we want to use N and L that are not fixed but instead vary.

But there's another approach and that's through a perfect hashing function that is a bijection *starting* from arrays and landing in positive integers. Given such a function ```p``` we modify the previous approach as follows:

Given ```i``` create a matrix ```IndexConvert(i)=p(A_i)```. Now given ```i,j``` get the two matrices ```M_i,M_j``` and save the data into a cell as 

```Data(IndexConvert(i),IndexConvert(j))={A_


