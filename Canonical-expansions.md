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

Canonical expansions are at the foundation of the ASA methodology and are used to map the user application to a canonical DAG that
can be analyzed and scheduled.

A library node expansion is considered to be canonical if:
- the expansions consist only by a single SDFG state, in such a way it can be fully inlined in the parent SDFG;
- for the sake of analyzability, data movements volumes must be fully defined at the inlining time (i.e., not relying on symbolic expressions)
- whenever possible, it favors streamability (current streaming transformation looks at map scopes)
<!-- -  discuss the case when you need transients for multi-dimensional data like the gather or reduce -->


We distinguish between:
- library nodes that can be directly lowered into canonical tasks by their own: this is the case if their own expansion already respects the requirements above. For example, certain element-wise operators in DaCeML (e.g., `Add`, `Sub`, ...) fall into this category.
- library nodes that need a canonical expansion: for example, Matrix-Vector multiplication
- library nodes that need multiple lowering, by means of _composite_ expansions: in this case the library node is  lowered in a collection
of canonical nodes (or nodes that have canonical expansion). This is the case of Matrix-Matrix multiplication for which we offer expansions that implement it by using matrix-vector multiplication, outer product, etc. (see the expansions under `canonical_libnodes/`)


### How to add a new canonical libnode or a canonical expansion

TBD

<!-- Good practices/things to mention: 
1. have a test for any new canonical libnode expansion 
2. test that DSE works with that 
3. Convention on how to explicitely indicate buffernodes: _bn suffix 
4. for validation Maps must be sequential if accumulation is present -->



