##Doubles vs ints

### Current Implementation: 

Currently with very few exceptions all our variables are doubles i.e. 64-bit floating points. This might be suprising since all matrices have integer entries so it would initially seem that int64 types are a better alternative, both for accuracy and speed. But there's a critical problem with using integers instead of floating points:

1. MATLAB does not natively support multiplication of integer matrices. This not a limitation of MATLAB perse, but rather of the library used to perform these computations, the Intel MKL (Math Kernel Library). This closed source library includes highly optimized and multithreaded algorithms for basic operations on matrices of floating points and is widely used for industrial and scientific purposes. Integer matrices and exact linear algebra are not nearly that prevalent hence the MKL has not been updated to support operations on them.

2. While we could easily write our own high level algorithms for operations on integer matrices, they would be dreadfully slow, many orders of magnitude slower than the low level MKL ones.

### Possible future implementation:

Perhaps in the future if we port the project to C++ we can use optimized libraries like Eigen and integer matrices for better accuracy and without a huge performance penalty. 

##Singles vs Doubles

The matrices involved in our computations can have arbitrarily large entries in absolute value. Still, the maximum value of these matrices increases very slow with n,m; in the range 0-50 the maximum value was 256. So it would seem that we could instead use singles (32-bit floating points) instead of doubles; this would increase performance and for the reason above should not reduce accuracy. There are two reasons why we haven't done that:

1. MATLAB initializes all variables as doubles by default. So we have to explicitly ask it for singles (converting from doubles to singles after initialization incurs a performance cost). This is very easy but takes a bit more code.

2. It's expected that when moving to C8 and beyond these maximum values are also increased. Therefore doubles might eventually be needed for accuracy, so we are essentially future-proofing.

3. Some of our general functions, like Smithoptional, very much need the extra precision when handling *random* matrices. While the matrices used by the C4 algorithms are very far from random, we didn't want to compromise on the generality of our general functions