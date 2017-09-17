# Experiments

Resource: Titan
* Cores: 299,008
* Nodes: 18,688 (16 cores)
* [Queues and queue policies](https://www.olcf.ornl.gov/kb_articles/titan-scheduling-policy/)
* Login node: userid@titan.ccs.ornl.gov
* DTN node: userid@dtn.ccs.ornl.gov

Workload:
* Executable: Gromacs compiled against OpenMPI v??
* System: ??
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