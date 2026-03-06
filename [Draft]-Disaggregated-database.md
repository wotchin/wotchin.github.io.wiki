OLAP
Memory disaggregation provide both the benefits and overhead of memory disaggregation. On one hand, a large disaggregated memory pool can prevent the processing of memory-intensive queries from being spilled to secondary storage. On the other hand, network communications for remote memory accesses are confirmed to be expensive for large queries. 

TELEPORT
TELEPORT is introduced as a new feature for optimizing memory-hungry analytics query processing performance. Specifically, TELEPORT is a compute pushdown framework that enables DBMSs to offload expensive operations close to data. Also, TELEPORT shows the necessity of providing compute offloading capabilities in disaggregated memory to optimize memory-intensive analytical query processing.

Farview
Farview is a memory disaggregation framework that supports operator offloading using FPGAs. It consists of three components: a network stack, memory stack, and operator stack. Farview implements database operators (e.g., projection, selection, groupby, and aggregation) by configuring the memory-attached FPGA to process the read ata from the memory stack. 

Redy
It offers a lower-latency alternative to SSDs, using disaggregated memory resources that would otherwise go to waste. 

Dremel
Dremel leverages disaggregated memory to decouple compute and intermediate shuffle state for distributed joins.

CXL-based

They evaluated the performance drop due to CXL-based memory
disaggregation using TPC-C and TPC-DS. The preliminary results
show that there is virtually no performance drop on TPC-C due to
prefetching, but there is 7% to 27% performance drop on TPC-DS

LeanStore