## From Math to Code

There are three fundamental ideas that make our code work:

- Homology of chain complexes of free Z modules can be algorithmically computed. Indeed, the differentials are turned into matrices that are then diagonalized via the Smith Normal Form.

- Free Mackey functors are determined on their bottom level. The higher levels are obtained by taking fixed points, and this can be done algorithmically on our matrices as long as equivariant bases are used (this is an ordered basis in which elements in the same orbit are written consecutively).

- Box products of Mackey functors are tensor products on the bottom level. This is not true for the higher levels, however using the bulletpoint above, higher levels are obtained by transferring. This is how box product of chains of free Mackey functors are computed.

These three ideas dictate our approach: We work primarily on the bottom level, before transferring to get the higher ones. Homology is computed in each level separately and transfers/restrictions/Weyl group actions for the homology Mackey functors are induced by the same operations on the chains. But the chains are always free, so we can also algorithmically compute these operations.

By converting all our differentials to matrices, using equivariant bases throughout, we can avoid any symbolic computations and instead work purely with linear algebra. From a computing standpoint, the advantage of linear algebra is the very wide industry support, ranging from scientific calculations to machine learning to video-game graphics. This means that the fundamental algorithms are

- Versatile and adaptable
- Trusted and accurate
- Highly optimized

The holy trinity!

## To MATLAB or not to MATLAB

Since we don't use any fancy symbolic computations, this project could very well be written in any programming language that includes a BLAS (basic linear algebra subprograms) library. 

MATLAB is one such example, but one that's particularly geared to numeric calculation with matrices. Its syntax is especially easy to use and write short and elegant code. This makes MATLAB an excellent prototyping device as the ideas of the previous paragraph can quickly be turned into code and our approach can then be evaluated in both accuracy and speed. But mainly it's the language that I (the main contributor) is most familiar with. 

But there are a few caveats to using MATLAB:

- It's not freely available to everyone.
- It's mostly geared to computation with floating points instead of integers (see the [Data Types](Data-Types) page on the Wiki).
- It uses a JIT (just-in-time) compiler so it will by design likely perform worse (in terms of runtime speed) than languages using AOT (ahead-of-time) compilers.

Depending on the needs of the C8 case and beyond, this project might be ported to C++, but for now, it's just MATLAB.

## Conventions

### Indexing

We store our chain complexes in ```cell``` types. Cells are arrays that can store arbitrary data, including matrices or other cells. However they must always be indexed on *positive* integers. That means that we usually have to change the "math index" to to the "MATLAB index". For example, the first differential in a chain complex is usually d_0; this would be stored in ```D{1}``` of our cell ```D```. If the chain complex is also indexed on negative numbers then even more indexing changes are needed. This is an important point to keep in mind when perusing the code. 