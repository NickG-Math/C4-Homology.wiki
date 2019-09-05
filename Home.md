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



## A brief overview of the functions in General:

### General purpose algorithms

#### ``` Smithoptimal ``` 

This is the usual Smith Normal Form algorithm over Z (or more general Euclidean domains) that works via row and column elimination (there are other more sophisticated algorithms, some of them stochastic). MATLAB also has a default Smith Normal Form function, but it only works for square invertible matrices so it's completely useless for our purposes. ``` Smithoptimal ``` has been optimized for speed when it comes to random matrices and works by first finding a nonzero entry that's minimum in absolute value, bringing it to the start and using it to eliminate, as much as possible, the corresponding row and column. The algorithm iterates until we get a diagonal matrix.

#### ``` Smithoptimalhedgeall ``` 

Very similar to ```Smithoptimal```, the main difference being that it does not perform the initial step to search for minimum entries. So it starts with the first element, using it to eliminate its row and column as much as possible, and swapping if a smaller element presents itself. For random matrices it is considerably slower compared to ``` Smithoptimal ```, but for the matrices used in the C4 computation it comes out ahead. This is because those matrices are highly symmetric, so it's very likely that the starting element is the minimum one and we are saving time by not searching.

#### ``` Homology ```

Computes the homology (kernel mod image) given two maps, the image of one contained in the kernel of the other. This is the usual algorithm based on the Smith normal form. ``` Homology``` also returns generators for the homology groups and a cell that we call ``` Smithvariables ``` which is used in the next function in this list.

#### ``` Homologyelement ```

Assume we are again given two maps, the image of one contained in the kernel K of the other, but now we are also given an element (or multiple elements) in the kernel K. Then ``` Homologyelement ``` writes this element in the basis provided by the generators computed by ``` Homology ```. This algorithm performs almost exactly the same calculations as ```Homology``` so to save on runtime, we also feed it the ``` Smithvariables ``` computed by homology. This way we can avoid recomputing the same Smith Normal Form.

#### ``` blkdiagopt ```
Given a matrix A and a nonnegative integer n, creates a block diagonal matrix with n blocks, all of them A. A more convenient version of the built in ```blkdiag``` function that also has lower overhead.

#### ``` altmatrix ```
Produces certain alternating matrices that appear in the Standard Chains of the C4 equivariant spheres. Not very important; it saves us writing some more code later on.

### Algorithms on free Mackey functors.

#### ``` transferdifferential ```

Transfers the differential from the bottom level to a higher level. This is one of two functions I haven't followed the best programming practices of preallocation and vectorization. That's because the vectorized version involves precomputing certain ranges that actually makes the function run slower. Ultimately, the code for this function could probably improve.

#### ``` transfergenerator ```,  ``` restrict ```, ``` action ```, ``` invres ```

The first two functions transfer/restrict a generator one level higher/lower respectively. The third computes the Weyl group action on a generator. The fourth takes an element that we know is Res(a) and returns a (the restriction is injective on free Mackey functors). The first three are optimized but the latter isn't because it's called so rarely that it doesn't matter.

### More advanced algorithms that involve the box product of Mackey functors

#### ```ranktransfer ```

Transfers the "rank" of a free Mackey functor, one level higher. By rank we mean the rank as a Z module; for example Z[C4] has rank 4 and if we transfer from bottom to middle level we get 2 (Z[C2]). On the other hand, transferring 2 (Z[C2]) from bottom to middle also returns 2 (Z[C2]) so this is a slightly more sophisticated halving. The use of ```ranktransfer``` becomes necessary when we have box products of Mackey functors. For example Z[C4] box Z[C2] has rank 8 as a Z module, but we instead choose to 

## The dependencies of our functions

We explain the dependency tree of our functions, i.e. which functions call other functions