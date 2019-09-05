Welcome to the C4-Homology wiki! 

This homepage contains a broad overview of the project that will be useful if you want to inspect the source code or contribute (let me emphasize here that everyone reading this is highly highly highly encouraged to commit their own ideas and code). The next step would be to check the sidebar of the wiki, located on the right, for a more in-depth (but still non technical) overview. After that you will be perfectly primed to read the source code.

## The repository is split into 4 folders as follows:

### General: 
This folder contains general purpose functions such us the Smith Normal Form, the homology of a complex and the box product of equivariant chains. It also contains transfer and restriction functions that work with power 2 cyclic groups that can be easily modified to work with prime power cyclic groups. Eventually we expect them to get general enough to include all cyclic groups.

### C4 Specific: 
This contains the algorithms that (together with the general purpose ones) compute the C4 homology of a point. They can serve as a template for the more general C2^n case but more changes would be needed.

### C4 Data: 
When using the functions in General or C4 specific, there are a few calculations that are constantly repeated. This folder contains functions that can perform these calculations once and save the results in .m files. These results are then loaded into a single variable ```Data``` of type struct. This is input for many of the functions in the other two folders. ```Data``` also includes variables that are fixed, such as a Mackey functor list that includes the names of the Mackey functors corresponding to their Lewis diagrams. 

### Test C4:
This contains functions that test the output of the C4 specific algorithms against the results in our paper. They can be used to either test those results (if one trusts the algorithms), or the algorithms (if one trusts the math). Ultimately, the best use of it is regression testing: If a change is made in the core algorithms, it's best to run these tests to make sure it's not a regression.



## A brief overview of the functions in each folder:

## General:

#### ``` Smithoptimal ``` 

This is the usual Smith Normal Form algorithm over Z (or more general Euclidean domains) that works via row and column elimination (there are other more sophisticated algorithms, some of them stochastic). MATLAB also has a default Smith Normal Form function, but it only works for square invertible matrices so it's completely useless for our purposes. ``` Smithoptimal ``` has been optimized for speed when it comes to random matrices and works by first finding a nonzero entry that's minimum in absolute value, bringing it to the start and using it to eliminate, as much as possible, the corresponding row and column. The algorithm iterates until we get a diagonal matrix.

#### ``` Smithoptimalhedgeall ``` 

Similar to ```Smithoptimal```, the main difference being that it does not perform the initial step to search for minimum entries. So it starts with the first element, using it to eliminate its row and column as much as possible, and swapping if a smaller element presents itself. For random matrices it is considerably slower compared to ``` Smithoptimal ```, but for the matrices used in the C4 computation it comes out ahead. This is because those matrices are highly symmetric, so it's very likely that the starting element is the minimum one and we are saving time by not searching.

## The dependencies of our functions

We explain the dependency tree of our functions, i.e. which functions call other functions