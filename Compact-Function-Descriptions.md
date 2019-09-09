We give compact descriptions of what every function in the repository does. For more complete descriptions run

```help FunctionName```

where ```FunctionName``` is the name of the function. This prints out the starting comments in the code of each function.

## Folder: General

### General purpose algorithms

#### ``` smithoptimal ``` 

This is the usual Smith Normal Form algorithm over Z that works via row and column elimination. MATLAB also includes a Smith Normal Form function, but it only works for square invertible matrices so it's completely useless for our purposes. ``` smithoptimal ``` has been optimized for speed against random matrices. It works by first finding a nonzero entry that's minimum in absolute value, bringing it to the start and using it to eliminate, as much as possible, the corresponding row and column. The algorithm iterates until we get a diagonal matrix.

#### ``` smithoptimalhedgeall ``` 

Very similar to ```smithoptimal```, the difference being that it does not perform the initial step to search for minimum entries. Instead it starts with the first element, using it to eliminate its row and column as much as possible, and swapping if a smaller element presents itself. For random matrices it is considerably slower than ``` smithoptimal ```, but for the matrices used in the C4 computation it comes out ahead. This is because those matrices are highly symmetric, so it's very likely that the starting element (or an element near it) is the minimum one and we are saving time by not searching.

#### ``` Homology ```

Given matrices f,g, this function computes the homology groups Ker(f)/Im(g) and their generators (in the basis f is written in). This uses the Smith normal form.

#### ``` Homologyelement ```

Given an element in Ker(f),  ``` Homologyelement ``` writes it as a linear combination of the generators given by ```Homology```.

#### ``` blkdiagopt ```
Given a matrix A and a positive integer n, ```blkdiagopt``` creates a block diagonal matrix with n blocks, all of them equal to A. This is a more convenient and faster version of ```blkdiag``` function provided by MATLAB.

#### ``` altmatrix ```
Produces certain alternating matrices that appear in the Standard Chains of our equivariant spheres. Not very important; it saves us writing some bigger matrices once.

### Functions on free Mackey functors.

#### ``` transferdifferential ```

Transfers the differential between free Mackey functors from the bottom level to a higher level. It's imperative that the differential is written with respect to equivariant bases and then the effect of transferring (taking fixed points) translates to summing certain columns and deleting certain rows in our matrix.

#### ``` transfergenerator ```,  ``` restrict ```, ``` action ```, ``` invres ```

The first two functions transfer/restrict an element one level higher/lower respectively. The third computes the Weyl group action on a generator. The fourth takes an element that we know is Res(a) and returns a (restriction is injective on free Mackey functors). 

#### The "rank" of a free Mackey functor

Any level of a free Mackey functor is the sum of Z[C4]'s, Z[C2]'s and Z's; the rank of that level is then an array of 4's, 2's and 1's that correspond to how many Z[C4]'s, Z[C2]'s and Z's we have. Example: Z[C4]+Z[C2]+Z[C4]+Z has rank [4,2,4,1]. This rank is used to transfer differentials of box products correctly.

#### ```ranktransfer ```, ```rankmult``` , ```rankBox```

The first transfers the rank one level higher, the second computes the rank of the tensor product of two modules and the third does the same but for chain complexes.

#### ```BoxDiff```

Computes our desired differential of the box product of chains of free Mackey functors on the bottom level (so box=tensor). It uses ```boxchangebasis``` and ```matrixmixer``` to achieve that.

#### ```matrixmixer```

Recall that the differential of the tensor product is d(x&otimes; y)=dx&otimes; y+(-1)<sup>|x|</sup>x&otimes; dy. The "left differential" is dx&otimes; y and the "right differential" is (-1)<sup>|x|</sup>x&otimes; dy. The ```matrixmixer``` function assembles the left and right differentials into the (total) differential.

#### The three bases

If we have bases for modules A,B then A&otimes;B can be canonically given two lexicographical bases, that we call left and right convenient bases. But if A,B are the bottom levels of free Mackey functors then they have equivariant bases and the tensor product also gets an equivariant basis, called the canonical one. The left and right convenient bases are used to write the left and right differentials in a simple manner (hence their designation as convenient). The canonical bases are used to transfer.

#### ```boxchangebasis```

Produces change of bases matrices from the left and right convenient bases to the canonical one, given the ranks of the Mackey functors being tensored. To do that it uses the ```changeofbasis``` function.

#### ```changeofbasis```

Given two bases, one of which is a permutation of the other, produces the change of basis matrix.

## Folder: C4 Specific

#### ``` C4Standard ``` 

Produces the bottom level of the standard chains (and their ranks) for an (n,m) sphere where n,m have the same signs, based on the usual equivariant decomposition.

#### ``` C4Diff``` 

Produces the bottom level of the chains for any (n,m) sphere. If n,m have the same signs it just calls ```C4Standard``` and otherwise it uses ```BoxDiff``` to box the chains given by ```C4Standard```. 

#### ``` C4kreindex``` 

Reindexes the homology index k so that it is always between 0 and abs(n)+2*abs(m). Due to our indexing of chains always starting at 1, this is necessary so as to have the same index k no matter the sign of n,m. See [Conventions](Conventions).

#### ``` C4Mackey``` 

Computes the k homology of the (n,m) sphere as a Mackey functor. It first gets the chain complex from ```C4Diff``` then transfers it to all higher levels and applies ```Homology``` levelwise. After that, ```transfergenerator, restrict, action``` are applied on the generators and the resulting elements are compared with the other generators using ```Homologyelement```.

#### ```C4mult``` 

Multiplies two generators and returns the result as a linear combination of the generators. The idea is to first restrict to the bottom level, then take the box product and finally use ```invres``` to cancel out the restriction.

## Folder: Data

#### ```write_C4_Mackey_List``` 

Writes the ```C4MackeyList``` variable in the C4_Mackey_List.mat file. This list is a dictionary between our notation of a Mackey functor and its Lewis diagram (i.e. its three levels, transfers, restrictions and Weyl group actions).

#### ```write_C4_Standard_Chains```

Writes the ```rankStandard, ChainsStandard``` variables in the C4_Standard_Chains.mat file. This is just the output of ```C4standard``` and is used for quick reference.


#### ```write_Look_Up```

Writes the ```ChangeBasis``` variable in the C4_Change_Basis.mat file. This is a lookup table of the change of basis matrices produced by ```boxchangebasis``` (see [The Lookup Table](The-Lookup-Table) for more details).

#### ```RankConstructor```

Enumerates the arrays used in the lookup table (it's the function f in [The Lookup Table](The-Lookup-Table))

#### ```write_Data```

Runs all the three write functions.

#### ```load_Data``` 

Loads all the written variables as fields of a single ```struct``` type variable. This is then fed as an input to many of our functions (the ```Data``` variable).

## Folder: Test C4

See the Readme.md file and the [Parallel Processing](Parallel-Processing) page for  ```test_Parallel_Code``` and ```distribute_Inputs_To_Workers```