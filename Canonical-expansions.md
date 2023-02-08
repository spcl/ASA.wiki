To perform DSE, the application SDFG is converted into a _Canonical Directed Acyclic Graph_ (Canonical DAG), that will be then
scheduled using the Streaming-Sched framework.


A Canonical DAG respects the following constraints:
- the DAG has a single source and a single sink node (they can be pseudo-node not performing actual work)
- each of its _computational_ node receives $I$ data elements from all the input edges and produces $O=RI$ data elements to its output edge. The constant $R$ indicates the production rate of the node. 
- the time that it will take for a given node to compute, depends on the amount of data being read or produced. It will take one time unit per element being produced or read. A computational node can _stream_ the output element as soon as they are ready (without waiting for the completion of the entire task).
- the DAG may have an arbitrary number of _buffer_ nodes. A buffer node will read the data from its input edge, and *once* all input elements have been stored, they are output $R$ times.

In DaCe _library nodes_ represent computations that can be lowered into concrete implementation. For example, a Matrix-Matrix multiplication can be lowered into a set of independent Matrix-Vector multiplications.
By default, the frameworks map a DaCe's library node to a DAG task, but this does not guarantee that the resulting DAG will be canonical, especially in the case of non-trivial operations. For this reason, we also offer a collection of expansions for DaCe library nodes whose expansions can be naturally converted to Canonical DAGs. We refer to them as _canonical expansions_.
The canonical expansions can be fully lowered and fully inlined to analyze data movements by means of the SDFG representation (see also how this is exploited in the [Application Space Exploration](https://github.com/spcl/ASA/wiki/Application-Space-Exploration) phase).


### Requirements for being a Canonical Expansion

A library node expansion is considered to be canonical if:
- the expansions consist only by a single SDFG state, in such a way it can be fully inlined in the parent SDFG;
- for the sake of analyzability, data movements volumes must be fully defined at the inlining time (i.e., not relying on symbolic expressions)
- whenever possible, it favors streamability (current streaming transformation looks at map scopes)
<!-- -  discuss the case when you need transients for multi-dimensional data like the gather or reduce -->


We distinguish between:
- library nodes that can be directly lowered into canonical tasks by their own: this is the case if their own expansion already respects the requirements above. For example, certain element-wise operator in DaCeML (e.g., `Add`, `Sub`, ...) fall into this category.
- library nodes that needs a canonical expansion: for example, Matrix-Vector multiplication
- libray nodes that needs multiple lowering




Canonical expansions are at the foundation of the ASA methodology, and are used to map the user application to a canonical DAG that
can be analyzed and scheduled.

The offered expansions are semantically correct, and can generate code (through DaCe) that validates if executed (see tests in the `tests/nodes` folder)


<!--  TODO: point to the wiki fior additional details? -->

### Good practices:
- have a test for any new canonical libnode expansion
- test that DSE works with that


### Canonical Lib Node


A canonical library node is a library node that can be mapped 1:1 to a canonical DAG node.

This means that:
- its expansion (lowering) can be fully inlined to analyze data movements
- its fully inlined expanded SDFG will read the same amount of data from all its input edges
    and produce the same amount of data to all output edges.


Examples are: matrix-vector multiplication, outer product.
<!-- Add a full example with figures: MV the lib node, its expansion, the corresponding canonical DAG -->


### Composite canonical expansion

Composite cannical expansions are for library node that are not canonical, but that can be "lowered" in a collection
of canonical nodes.

<!-- Add example MatMul -->

<!-- Convention on how to explicitely indicate buffernodes: _bn suffix -->


### How to create a canonical libnode expansion

Mention that:
- for validation Maps must be sequential if accumulation is present
- _bn for buffer_nodes

### Content of this folder

The expansions are organized in different subfolders:

- `blas/`: expansions for BLAS numerical routines (e.g., matrix-vector and matrix-matrix multiplications)
- `others`: other numerical routines (e.g., cholesky factorization, and matrix inversion)
- `ml/`: expansions for Machine Learning operator (to be used with DaCeML generated programs)
- `misc/`: utility expansions/library nodes that are used by other expansions (e.g., nodes for broadcasting/gathering data)
