For each Canonical DAG returned by the Application Space Exploration phase, we perform an Architecture Space Exploration phase.
Currently this consider different numbers of PEs, and different on-Chip memory sizes.

### Number of PEs

In this step, the Canonical DAG is scheduled for each of the possible number of PEs indicated by the user.

The Streaming-Sched framework is in charge of this, and by using different numbers of PEs we will have:
- different spatial blocks
- different degree of parallelism
- different off-chip accesses


### On-Chip Memory size

During DSE, the various On-Chip memory sizes indicated by the users are evaluated on the DAG scheduled for a given number of PEs.

Given a certain amount of on-chip memory, this phase will inspect all spatial blocks. For each spatial block, it must be decided which of the buffer nodes in the spatial block will be mapped into the on-chip space (maybe all of them don't fit).


Deciding what buffer node map on the given on-chip buffer space is another optimization problem (like knapsack). In particular we want to map the buffer nodes that will give us the highest revenue, that is the highest reduction in off-chip I/Os.
