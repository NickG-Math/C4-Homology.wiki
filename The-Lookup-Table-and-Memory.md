A cell array takes up more memory than the data it stores. This extra memory space is allocated to one header (112 bytes) for every entry of the cell. 

With that in mind here are some ways to reduce the memory taken up by the lookup table ```ChangeBasis```. We shall use the example of arrays with length up to 50; then ```ChangeBasis``` is a cell of size

```[2 1 50 4 4 4 4]```

and taking up 

```1120346672 Bytes```

### Idea 1.

Remove any empty entries from ```ChangeBasis```. To do that we first need to reshape it to a 1d cell and then we can remove empty entries. In our example, the new cell has size

```[1 1488]```

so we went from 25600 entries to just 1488, a 94% decrease. However in memory it takes up

```1120153776 Bytes```

which is less than 1% decrease. So this idea is not useful (also the reshaping means that we will need an extra function to translate our 7 indices to one linear index, thus this approach will also be much slower).


