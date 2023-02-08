To convert the user application SDFG into a Canonical DAG we use the multi-level and data-centric  SDFG intermediate representation. This allow:
- to programmatically lower high-level operations (e.g., Matmuls) into their canonical representations;
- enable data-access patterns analysis to detect which communications can be streamed or necessitate buffering nodes.

For the lowering into canonical representation, we use canonical expansions. Please refer to [this page](https://github.com/spcl/ASA/wiki/Canonical-expansions/) for more details.


Here we discuss more on the data movement analysis

### How buffer nodes are detected

Once we have a Canonical SDFG we want to map into a Canonical DAG.
One of things that we should consider here is whether or not we should insert buffer nodes.

To be completed.
<!--
This is partially documented in dse/dse.py:is_buffer_node.

- transients are assumed to be prone to streaming
- non transients are checked for streambility
-->