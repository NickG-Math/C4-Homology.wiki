We give compact descriptions of what every function in the repository does.

## Folder: General

### General purpose algorithms

#### ``` Smithoptimal ``` 

This is the usual Smith Normal Form algorithm over Z (or more general Euclidean domains) that works via row and column elimination (there are other more sophisticated algorithms, some of them stochastic). MATLAB also has a default Smith Normal Form function, but it only works for square invertible matrices so it's completely useless for our purposes. ``` Smithoptimal ``` has been optimized for speed when it comes to random matrices and works by first finding a nonzero entry that's minimum in absolute value, bringing it to the start and using it to eliminate, as much as possible, the corresponding row and column. The algorithm iterates until we get a diagonal matrix.

#### ``` Smithoptimalhedgeall ``` 

Very similar to ```Smithoptimal```, the main difference being that it does not perform the initial step and search for minimum entries. Instead it starts with the first element, using it to eliminate its row and column as much as possible, and swapping if a smaller element presents itself. For random matrices it is considerably slower compared to ``` Smithoptimal ```, but for the matrices used in the C4 computation it comes out ahead. This is because those matrices are highly symmetric, so it's very likely that the starting element is the minimum one and we are saving time by not searching.

#### ``` Homology ```

Computes the homology (kernel mod image) given two maps, the image of one contained in the kernel of the other. This is the usual algorithm based on the Smith normal form. ``` Homology``` also returns generators for the homology groups and a cell that we call ``` Smithvariables ``` which is used in  ``` Homologyelement ```.

#### ``` Homologyelement ```

Assume we are again given two maps, the image of one contained in the kernel K of the other, but now we are also given an element in the kernel K. Then ``` Homologyelement ``` writes this element as a linear combination of the generators computed by ``` Homology ```. This algorithm performs almost exactly the same calculations as ```Homology``` so to save on runtime, we also feed it the ``` Smithvariables ``` computed by ```Homology```. This way we can avoid recomputing the same Smith Normal Form.

#### ``` blkdiagopt ```
Given a matrix A and a nonnegative integer n, this creates a block diagonal matrix with n blocks, all of them equal to A. This is a more convenient and faster version of ```blkdiag``` function provided by MATLAB.

#### ``` altmatrix ```
Produces certain alternating matrices that appear in the Standard Chains of equivariant spheres. Not very important; it saves us writing some more code later on.

### Algorithms on free Mackey functors.

#### ``` transferdifferential ```

Transfers the differential between free Mackey functors from the bottom level to a higher level. This is one of two functions I haven't followed the best programming practices of preallocation and vectorization. That's because the vectorized version involves precomputing certain ranges that actually makes the function run slower. Ultimately, the code for this function could probably improve.

#### ``` transfergenerator ```,  ``` restrict ```, ``` action ```, ``` invres ```

The first two functions transfer/restrict a homology generator one level higher/lower respectively. The third computes the Weyl group action on a generator. The fourth takes an element that we know is Res(a) and returns a (the restriction is injective on free Mackey functors). The fourth function could be improved (although it's called so rarely that it won't really matter).

#### The rank of a free Mackey functor

Any level of a free Mackey functor is the sum of Z[C4]'s, Z[C2]'s and Z's; the rank is then an array of 4's, 2's and 1's that correspond to how many Z[C4]'s, Z[C2]'s and Z's we have. Example: Z[C4]+Z[C2]+Z[C4]+Z has rank [4,2,4,1]. This rank is necessary to transfer differentials of box products correctly.

#### ```ranktransfer ```, ```rankmult```

The first transfers the rank one level higher, while the second computes the rank of the box product of two free Mackey functors given their ranks.

#### ```Box```

Computes the box product of chains of free Mackey functors. It uses ```boxchangebasis``` and ```matrixmixer``` to achieve that.

#### ```matrixmixer```

Assembles the left and right differentials of the box product to the total differential. Recall that the differential of the box product is d(x\otimes y)=dx\otimes y+(-1)^{|x|}x\otimes dy and we define the left and right differentials to be the first and second summands respectively.

#### The three bases

If we have bases for modules A,B then the tensor product can be canonically given two different bases, that we call left and right convenient bases. But if A,B are the bottom levels of free Mackey functors then they have equivariant bases and so does the tensor product. It's imperative that we use these equivariant bases to transfer our differentials, and we refer to them as the canonical bases. The reason we consider the left and write convenient bases is that the left and right differentials can most easily written in terms of them respectively (hence the designation as convenient).

#### ```boxchangebasis```

Produces change of bases matrices from the left and right convenient bases to the canonical one, given the ranks of the Mackey functors being tensored. To do that it uses the ```changeofbasis``` function.

#### ```changeofbasis```

Given two bases, one of which is a permutation of the other, produces the change of basis matrix. Very simple code.

## Folder: C4 Specific

#### ``` C4Standard ``` 

Produces the bottom level of the standard chains (and their ranks) for an (n,m) sphere where n,m have the same signs, based on the usual equivariant decomposition.

#### ``` C4allChains``` 

Produces the chains for any representation sphere. If n,m have the same signs it just calls ```C4Standard``` and otherwise it uses ```Box``` to box the chains given by ```C4Standard```. After that it transfers using ```transferdifferential``` to all higher levels.

#### ``` C4kreindex``` 

Reindexes the homology index k so that it is always between 0 and abs(n)+2*abs(m). Due to our indexing of chains always starting at 1, this is necessary so as to have the same index k no matter the sign of n,m. 

#### ``` C4Mackey``` 

Computes the k homology of the (n,m) sphere as a Mackey functor. It first calls ```Homology``` on the answer given by ```C4allChains```, and then runs ```transfergenerator```, ```restrict``` and ```action``` on the generators to get their transfers, restrictions and Weyl group actions as new elements; finally it uses ```Homologyelement``` to write said elements in terms of the generators.

#### ```C4mult``` 

Multiplies two generators given as [k,n,m] and [k',n',m'] and returns the result as a linear combination of the generators in [k+k',n+n',m+m']


## Folder: Data

#### ```write_C4_Mackey_List``` 

Writes the ```C4MackeyList``` variable in the C4_Mackey_List.mat file. This list is a dictionary between our notation of a Mackey functor and its Lewis diagram (i.e. its three levels, transfers, restrictions and Weyl group actions).

#### ```write_C4_Standard_Chains```

Writes the ```rankStandard, ChainsStandard``` variables in the C4_Standard_Chains.mat file. This is just the output of ```C4standard``` and is used for quick reference, instead of precomputing everytime.


#### ```write_C4_Change_Basis```

Writes the ```ChangeBasis``` variable in the C4_Change_Basis.mat file. This is a lookup table of the change of basis matrices produced by ```boxchangebasis```. It also writes the variables ```longprimelist``` , ```linearToMatrix```, ```primeToLinear``` that are used for the hashing function in the lookup table (see [The Lookup Table](The-Lookup-Table) page for more details).

#### ```matrixToLinear```

Takes an array and hashes it to a positive integer. This is used as index of the ```ChangeBasis``` variable above. See [The Lookup Table](The-Lookup-Table) page for more details. 

#### ```write_Data```

Runs all the three write functions.

#### ```load_Data``` 

Loads all the written variables into a single ```Data``` variable. This is used as an input for almost all our functions other than the general purpose algorithms.

## Folder Test C4

See the readme file for more details.