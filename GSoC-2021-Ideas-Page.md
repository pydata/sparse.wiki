## About PyData/Sparse
PyData/Sparse is a software project that provides sparse arrays for the PyData ecosystem, conforming to the NumPy API. That's a lot to digest, so let's break it down:

#### What is a sparse array?
A sparse array is one that has a lot of zeros in it. Except in this package, we can also treat other arrays as sparse: Ones that have a lot of the same non-zero values in them.

#### Why is this important?
Because we don't have infinite memory or computational power, so it's important to make the best use of it possible. If we "skip over" the zeros when doing computations, it will be a lot faster. In practice, this also means keeping track of where the zeros are, so that also has some extra overhead.

#### What does "conforms to the NumPy API even mean"?
It means you can use it mostly as you would use NumPy. In fact, if you *do* try using it, some of the familiar functions, like `np.max`, `np.exp` etc. work on arrays provided by this project.

#### Who uses this package?
A lot of people, actually. Sparse arrays are important in physics and simulations, as well as electron microscopy. If you look [at the public dependents](https://github.com/pydata/sparse/network/dependents), you'll even find some COVID-19 research done with this package.

#### How do I get involved?
Look at our [contributing](https://sparse.pydata.org/en/stable/contributing.html) page! There are a lot of great instructions there. Our source code is [hosted here](https://github.com/pydata/sparse).

#### What technologies are used?
Currently, we use mainly [Numba](http://numba.pydata.org/), a package that makes Python go faster than it normally does. However, we are considering using other approaches, such as leveraging research by the TACO team to make things faster. For the curious reader, here's a [PhD thesis from the pioneer of the topic](http://fredrikbk.com/publications/kjolstad-thesis.pdf). Most of our ideas are in that direction.

### Getting in Touch
Our [Gitter Channel](https://gitter.im/pydata/sparse) is the best place to get in touch, or to ask if something should go someplace else. We also have an [issue tracker](https://github.com/pydata/sparse/issues) for the more experienced among you!

### Getting Started
We have a [contributing page](https://sparse.pydata.org/en/stable/contributing.html) that we'll link to as the go-to source for how to get started. If you get stuck, just see above on how to contact us!

## Writing your GSoC Application
Usually, your GSoC application has to be a true "game plan" if what you'd like to achieve. It has to be hashed out in enough detail so we are reasonably sure you can make it to the very end. We'd like to remind you that the tile of the sub-org, in this case "PyData/Sparse", must be in the title of your application. We'd also like to point you to [Google's own instructions](https://google.github.io/gsocguides/student/writing-a-proposal) for writing GSoC proposals.
 
### Project Ideas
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