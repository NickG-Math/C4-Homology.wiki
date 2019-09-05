## From Math to Code

There are three fundamental ideas that make our code work:

- Homology of chain complexes of free Z modules can be algorithmically computed. Indeed, we can turn our differentials into matrices and then use the Smith Normal Form to diagonalize them.

- Free Mackey functors are determined on their bottom level. The higher levels are obtained by taking fixed points, and this can be done algorithmically on our matrices as long as we write them in an equivariant basis (this is an ordered basis in which elements in the same orbit are written consecutively).

- Box products of Mackey functors are tensor products on the bottom level. This is not true for the higher levels, however using the bulletpoint above, we can get the higher levels by transferring (box products of free Mackey functors are free). This allows us to compute the box product of chains of free Mackey functors

These three ideas dictate our approach: We work primarily on the bottom level, before transferring to get the higher ones. Homology is computed in each level separately and transfers/restrictions/Weyl group actions for the Mackey functors in homology are induced by the same operations on the chains. But the chains are always free, so we can also algorithmically compute them.

By converting all our differentials to matrices, using equivariant bases throughout, we can avoid any symbolic computations and their associated overhead and instead work purely with linear algebra which enjoys wide industry support.

## To MATLAB or not to MATLAB

Since we don't use any fancy symbolic computations, this project could very well be written in any programming language that includes a BLAS (basic linear algebra subprograms) library. 

MATLAB is one such example, but one that's particularly geared to numeric calculation with matrices. Its syntax is particularly easy to use and can write short and elegant code with very few commands. This makes MATLAB an excellent prototyping device as the ideas above can quickly be turned into code and the specific approach can be then evaluated in both accuracy and speed.  

There a few problems when it comes to MATLAB:

- It's not freely available to everyone
- It's mostly geared to computation with floating points instead of integers (see the [Data Types](Data-Types) page on the Wiki)
- It uses a JIT (just-in-time) compiler so it will by design likely perform worse (in terms of runtime speed) than languages using AOT (ahead-of-time) compilers.

 

## Conventions

### Indexing Problems

We store our chain complexes in ```cell``` types. Cells are arrays that can store arbitrary data, including matrices or other cells. However they must always be indexed on *positive* integers. That means that we usually have to reindex from the math indexing to the MATLAB indexing. For example, the first differential in a chain complex is d_0; this would be stored in D{1}. If our chain complex is not just indexed on nonnegative integers, we have to do more indexing changes.