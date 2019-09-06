If you plan to contribute, always keep in mind the following practices (ordered semi-randomly)

- Run the test functions for regression checking
- To see bottlenecks and quantify performance, use the MATLAB profiler (for parfor loops use ```timeit``` instead)
- Leave comments explaining what the code does
- Avoid loops and instead vectorize
- Use ```bsxfun``` for more advanced vectorization
- Write functions, not scripts (OK scripts are fine in some cases)
- Don't use global variables (it's OK to temporarily use them for quick debugging)
- Careful when using overloaded functions like ```diag``` that operate differently on arrays vs matrices.