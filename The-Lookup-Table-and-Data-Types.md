We examine a few ways to store the lookup table ```ChangeBasis``` and the consequences for both memory and performance. 

In our experiments we use the example of the lookup table with first array of length 1 and second array of length up to 50; then ```ChangeBasis``` is a cell of size

```[2 1 50 4 4 4 4]```

To evaluate performance we run ```test_Sigma_Minus_Lambda_Mult``` for ranges ```rangeN1=rangeN2=rangeM1=rangeN2=8``` with the profiler on. 

### Baseline. 

We use the default ```double``` type for storage. Then the memory taken is

```1120346672 Bytes```

and the total time is

```81.604 s```

**All our memory and performance percentages will be against these baseline numbers**


### Idea -1.


#### Background:
A cell array takes up more memory than the data it stores. This extra memory space is allocated to one header (112 bytes) for every entry of the cell. So we can save on memory by deleting the empty entries.

#### Implementation:
Reshape ```ChangeBasis``` to a 1d cell and remove empty entries. In our example, the new cell has size

```[1 1488]```

so we went from 25600 entries to just 1488, a 94% decrease. However in memory it takes up

```1120153776 Bytes```

which is less than 1% decrease. No real savings. Moreover, reshaping means that we will need an extra function to translate our 7 indices to one linear index, rendering this approach much slower.

### Idea 1.

#### Background:

```logical``` types take up 1 byte (not 1 bit!) while ```double``` types take up 8 bytes. So matrices that only have entries 0,1 are better stored as ```logical```.

#### Implementation:
The logical ```ChangeBasis```  takes up

```140357942 Bytes```

which is about an 88% decrease (8 times less). The new total time is

```82.183 s```

so 0.3% slower (within the margin of error).

### Idea 2.

#### Background: 
```sparse``` matrices record only their nonzero values, so they can save a lot on memory depending on how dense the matrix is. Fortunately, our change of basis matrices only have one nonzero entry per row and column, so they are extremely sparse. Performance with using sparse matrices could be better or worse depending on how they are used.

#### Implementation: 

The sparse ```ChangeBasis``` takes up

```8770448 Bytes```

which is about a 99.2% decrease. The new total time is

```74.193 s```

so 9.1% faster!


### Idea 3.

Use sparse and logical. Then ```ChangeBasis``` takes up

```6320742 Bytes```

which is about a 99.5% decrease. The total time is
```77.072 s```

so 5.6% faster (it's within the margin of error of Idea 2).


### Note

The additive structure computation uses the length=1 case exclusively, and there is really no problem using ```double``` for the Data here. In fact that's desirable for speed (otherwise we incur a 6% slowdown in ```test_Sigma_Minus_Lambda``` and ```rangeN=rangeM=13```). 

### Conclusion

It's best to use sparse double matrices for when our arrays have length>1. For length=1 we can just use doubles and enjoy 0 overhead. This is the current implementation. 