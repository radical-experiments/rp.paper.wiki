# Experiments

Resource: Titan
* Cores: 299,008
* Nodes: 18,688 (16 cores)
* [Queues and queue policies](https://www.olcf.ornl.gov/kb_articles/titan-scheduling-policy/)
* Login node: userid@titan.ccs.ornl.gov
* DTN node: userid@dtn.ccs.ornl.gov

Queue policies in \#cores instead of \#nodes:

| Bin | Min Cores | Max Cores | Max Walltime (Hours) | Aging Boost (Days) |
|-----|-----------|-----------|----------------------|--------------------|
| 1   | 180000    | —         | 24                   | 15                 |
| 2   | 60000     | 179984    | 24                   | 5                  |
| 3   | 5008      | 59984     | 12                   | 0                  |
| 4   | 1016      | 4992      | 6                    | 0                  |
| 5   | 16        | 1000      | 2                    | 0                  |

Workload:
* Executable: Gromacs compiled against OpenMPI v??
* Executable runtime: ~15 minutes
* Physical system: ??
* Input files: ??

Runs:
* \#units: >= 65,536
* \#cores: <= 299,008
* walltime: 1 hour total


## Weak Scalability
Definition: how the solution time varies with the number of processors for a fixed problem size per processor

|N runs| N tasks | N core/task | N generations | N pilot | N core/pilot | Resource |
|------|---------|-------------|---------------|---------|--------------|----------|
| 2    | 128     | 8           | 1             | 1       | 1024         | Titan    |
| 2    | 256     | 8           | 1             | 1       | 2048         | Titan    |
| 2    | 512     | 8           | 1             | 1       | 4096         | Titan    |
| 2    | 1024    | 8           | 1             | 1       | 8192         | Titan    |
| 2    | 2048    | 8           | 1             | 1       | 16384        | Titan    |
| 2    | 4096    | 8           | 1             | 1       | 32768        | Titan    |
| 2    | 8192    | 8           | 1             | 1       | 65536        | Titan    |
| 2    | 16384   | 8           | 1             | 1       | 131072       | Titan    |
| 2    | 32768   | 8           | 1             | 1       | 262144       | Titan    |

## Strong Scalability
Definition: how the solution time varies with the number of processors for a fixed total problem size

|N runs| N tasks | N core/task | N generations | N pilot | N core/pilot | Resource |
|------|---------|-------------|---------------|---------|--------------|----------|
| 2    | 65536   | 8           | 512           | 1       | 1024         | Titan    |
| 2    | 65536   | 8           | 256           | 1       | 2048         | Titan    |
| 2    | 65536   | 8           | 128           | 1       | 4096         | Titan    |
| 2    | 65536   | 8           | 64            | 1       | 8192         | Titan    |
| 2    | 65536   | 8           | 32            | 1       | 16384        | Titan    |
| 2    | 65536   | 8           | 16            | 1       | 32768        | Titan    |
| 2    | 65536   | 8           | 8             | 1       | 65536        | Titan    |
| 2    | 65536   | 8           | 4             | 1       | 131072       | Titan    |
| 2    | 65536   | 8           | 2             | 1       | 262144       | Titan    |