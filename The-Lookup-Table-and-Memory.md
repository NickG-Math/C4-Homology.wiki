A cell array takes up more memory than the data it stores. This extra memory space is allocated to one header (112 bytes) for every entry of the cell. 

With that in mind here are some ways to reduce the memory taken up by the lookup table ```ChangeBasis```. We shall use the example of arrays with length up to 50; then ```ChangeBasis``` is a cell of size

```[2,1,50,4,4,4,4]```

and taking up 

```1120346672 Bytes```

- Remove any empty entries from the 7dimensional cell ```ChangeBasis```. Eg for arrays of length 50, 