1. LLVM Back-end for the Tensor Algebra Compiler (TACO)
    * **Description:** The TACO project does some JIT compilation in an ad-hoc manner by writing out `*.c` files, compiling them and dynamically linking them into the executable. We would like to have a back-end for TACO that produces LLVM bytecode using the LLVM C++ API, and also compiles it in-memory.
    * **Skills:** LLVM bytecode, LLVM C++ API
    * **Difficulty Level:** Hard
    * **Related Readings/Links:**
        * The [research paper](https://arxiv.org/abs/1804.10112) that moved to the current method of code generation.
        * Some [partial work](https://github.com/Quansight-Labs/taco/tree/llvm-backend) on the back-end so far.
        * A [pull request](https://github.com/tensor-compiler/taco/pull/171) with an old LLVM version.
    * **Potential mentors:** Guilherme Leobas ([@guilhermeleobas](https://github.com/guilhermeleobas)), Hameer Abbasi ([@hameerabbasi](https://github.com/hameerabbasi))
2. Completion of Python Bindings for the TACO compiler
    *  **Description:** The TACO project has partial Python bindings, but these are missing tests and API coverage. We'd like to add some tests and more API coverage to the Python bindings.
    * **Skills:** C++/`pybind11` knowledge
    * **Difficulty Level:** Medium
    * **Related Readings/Links:**
        * The [documentation](http://tensor-compiler.org/docs/index.html) for TACO.
        * The [documentation](https://pybind11.readthedocs.io/en/stable/reference.html) for `pybind11`.
        * The [source](https://github.com/tensor-compiler/taco/tree/master/python_bindings) you'll have to change.
    * **Potential mentors:** Dale Tovar ([@daletovar](https://github.com/daletovar)), Hameer Abbasi ([@hameerabbasi](https://github.com/hameerabbasi))
3. Creating a `conda-forge` package for TACO
    *  **Description:** The TACO project has no `conda-forge` package. We'd like to have one so we can depend on it in PyData/Sparse
    * **Skills:** CMake/`conda` packaging knowledge
    * **Difficulty Level:** Medium
    * **Related Readings/Links:**
        * The [relevant documentation](https://conda-forge.org/docs/maintainer/adding_pkgs.html) for `conda-forge`.
        * The [main `CMakeLists.txt`](https://github.com/tensor-compiler/taco/blob/master/CMakeLists.txt) for the project.
    * **Potential mentors:** John Lee ([@leej3](https://github.com/leej3)), Hameer Abbasi ([@hameerabbasi](https://github.com/hameerabbasi))
4. CSR/CSC format support and performance
    *  **Description:** The `sparse` project has the `GCXS` format, which is a generalization of `CSR`/`CSC`. Ideally, we'd like to special case it for `CSR`/`CSC` as well as have better performance for certain operations.
    * **Skills:** Python knowledge, data structures and algorithms
    * **Difficulty Level:** Easy
    * **Related Readings/Links:**
        * The [documentation](https://sparse.pydata.org/en/latest/generated/sparse.GCXS.html) for `GCXS`.
        * The [source tree](https://github.com/pydata/sparse/tree/master/sparse/_compressed) for `GCXS`.
    * **Potential mentors:** Dale Tovar ([@daletovar](https://github.com/daletovar)), Hameer Abbasi ([@hameerabbasi](https://github.com/hameerabbasi))