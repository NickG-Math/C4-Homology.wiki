We examine a few ways to store the lookup table ```ChangeBasis``` and the consequences in both memory and performance. 

For memory, we use the example of the lookup table with first array of length 1 and second array of length up to 50; then ```ChangeBasis``` is a cell of size

```[2 1 50 4 4 4 4]```

For speed, we run ```test_Sigma_Minus_Lambda_Mult``` for ranges ```rangeN1=rangeM1=7``` and ```rangeN2=rangeM2=5``` with the profiler on. 

### Idea 0. 

Use the default ```double``` type for storage. Then the memory taken is

```1120346672 Bytes```

and the total time is

```46.708 s```

**All our memory and performance percentages will be against these numbers**


### Idea 1.


#### Background

A cell array takes up more memory than the data it stores. This extra memory space is allocated to one header (112 bytes) for every entry of the cell.

#### Implementation 

Reshape ```ChangeBasis``` to a 1d cell and remove empty entries. In our example, the new cell has size

```[1 1488]```

so we went from 25600 entries to just 1488, a 94% decrease. However in memory it takes up

```1120153776 Bytes```

which is less than 1% decrease. So this idea is not useful (also the reshaping means that we will need an extra function to translate our 7 indices to one linear index, thus this approach will also be much slower).

### Idea 2.

#### Background:

```logical``` types take up 1 byte (not 1 bit !) while ```double``` types take up 8 bytes. So matrices that only have entries 0,1 are better stored as ```logical```.

#### Implementation:
The logical ```ChangeBasis```  takes up

```140357942 Bytes```

which is about an 88% decrease (8 times less). But operating with logical matrices is slower: The new total time is

```48.805 s```

so 5% slower.

### Idea 3.

#### Background: 
```sparse``` matrices record only their nonzero values, so they can save a lot on memory depending on how dense the matrix is. 

#### Implementation: 

The sparse ```ChangeBasis``` then takes up

```8770448 Bytes```

which is about a 99.2% decrease. Operating with sparse matrices can be slower or faster: The new total time is

```39.685 s```

so 15% faster! Quite surprising!


### Idea 4.

Use sparse and logical. Then ```ChangeBasis``` then takes up

```6320742 Bytes```

which is about a 99.5% decrease. The total time is
```39.323 s```

so again 15% faster.


### Note

The additive structure computation uses the length=1 case exclusively, and there is really no problem using ```double``` for the Data here. In fact that's desirable for speed (otherwise we incur a 6% slowdown in ```test_Sigma_Minus_Lambda``` and ```rangeN=rangeM=13``` 

#### Conclusion

It's best to use logical+sparse arrays for when our arrays have length>1. For length=1 we can just use doubles for no overhead. This is the current implementation. 