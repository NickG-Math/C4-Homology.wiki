## The repository is split into 4 folders as follows:

### General: 
This folder contains general purpose functions such asthe Smith Normal Form, the homology of a complex and the box product of chains of Mackey functors. It also contains transfer and restriction functions that work with power 2 cyclic groups but can be easily modified to work with prime power cyclic groups. Eventually we expect them to get general enough to include all cyclic groups.

### C4 Specific: 
This contains the algorithms that (together with the general purpose ones) compute the C4 homology of a point. They can serve as a template for the more general C2^n case but a few more changes would be needed.

### C4 Data: 
When using the functions in General or C4 specific, there are a few calculations that are constantly repeated. This folder contains functions that can perform these calculations once and save the results in .mat files. These results are then loaded into a single variable ```Data``` and then fed as input to many of the functions in the other two folders. ```Data``` also includes variables that are fixed, such as dictionary between Lewis diagrams and the names of Mackey functors that appear in our paper, so it is necessary to load this variable for our functions to work (there is another variable ```use_Data``` that specifies if we want to do the precomputing or not.

### Test C4:
This contains functions that test the output of the C4 specific algorithms against the results in our paper. They can be used to either test those results (if one trusts the algorithms), or the algorithms (if one trusts the math). Ultimately, the best use of them is regression testing: If a change is made in the core algorithms, it's best to run these tests to make sure our code returns the same results and it's not been made slower.
