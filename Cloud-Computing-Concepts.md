# Hardware As a Service (HaaS)
# Infrastructure As a Service (IaaS)
# Platform as a Service (PaaS)
# Software as a Service (SaaS)
# Cloud Computing Problem 
* Scale
* On-Demand Access
* Data-intensive
* New Programming
## Operating System
## Distributed System
* is a collection of entities, each of which is Autonomous, programmable, Asynchronous and failure prone, and which communicate through an unreliable communication medium.

## Process
### Stack
### Heap
### Registers

# Challenges in Distributing Systems:
* Failures  
* Scalability
* Asynchrony : clock skew and clock drift
* Concurrency : 1000s of machines interacting with each other accessing the same data.

# MapReduce
## Map 
* Processes each record sequentially and independently
*  map square (1,2,3,4) --> (1,4,9,16)
* Map task's output is sorted ( e.g., Quick sort)

## Reduce
* Processes set of all records in batches
* ( +16 (+ 9 (+ 4  1) ) )  output is 30
* Reduce Task's input is sorted( e.g., Merge sort)

# Yet Another Resource Manager (YARN)

##  Global Resource Manager (RM)
> Scheduling
## Per-Server Node Manager (NM)
>  Daemon and Server Specific functions
## Per-Application(job) Application Master (AM)
> Container Negotiation with RM and NMs

> Detecting task failures of that job


