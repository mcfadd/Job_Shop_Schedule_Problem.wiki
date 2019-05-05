# Job Shop Schedule Problem Description

The specific JSSP problem this program attempts to solve is classified as the  
**Partial Flexible Job Shop Scheduling Problem With Sequence Dependent Setup Times**  
For more general information information on job shop scheduling see https://en.wikipedia.org/wiki/Job_shop_scheduling.

**Description**

Given m machines with different run speeds and n jobs which have a varying number of tasks that need to be completed, create a program that schedules the tasks from all jobs on the machines such that the completion time (i.e. make span) is minimized.

 
* Each Task has a set amount of pieces that needs to be processed for the task to be complete.
* The machines all have different run speeds.
* Certain tasks can be run in parallel on these machines.
* Each task has a sequence dependent setup time. Setup times are encoded in sequenceDependencyMatrix.csv, where the columns represent the preceding job task, and the rows represent the current job task.
* If a task is the first to run on a machine there will be no setup time.

**Constraints**  
* On a machine, there can be no overlap in start and end times for any job task.
* Tasks within the same job cannot be started unless all other tasks within the same job with a sequence number less than the current task are complete.
* Each task can only be run on certain machines.

**Data**  
* [jobTasks.csv](https://github.com/mcfadd/Job_Shop_Schedule_Problem/tree/master/data/data_set2/jobTasks.csv): Contains an ordered list of all job tasks and their sequence numbers, usable machines, and pieces
* [machineRunSpeed.csv](https://github.com/mcfadd/Job_Shop_Schedule_Problem/blob/master/data/data_set2/machineRunSpeed.csv): Contains a list of all machine ids and run speeds
* [sequenceDependencyMatrix.csv](https://github.com/mcfadd/Job_Shop_Schedule_Problem/blob/master/data/data_set2/sequenceDependencyMatrix.csv): Contains a matrix of job-task setup times.  

The rows of sequenceDependencyMatrix.csv represent the current job-task in the form j_t where j is the job id and t is the task id. The columns represent the previous job task. A matrix value at index (j_t, x_y) represents the setup time to schedule job-task j_t after job-task x_y on a machine. matrix values with the value -1 represent cases where the current job task (row) would never be scheduled after the previous job task (column).

## Solution Formulation

A solution is formulated as a matrix of operations where an operation is a vector consisting of job id, task id, sequence number, machine for the task to run on, and number of pieces to process. The order of the operations (rows) in the solution matrix determines the order in which the operations are scheduled.

For example, below is a feasible solution to a problem instance with 3 jobs, and 2 machine.  
Each row represents an operation in the form [job id, task id, sequence number, machine number, pieces].  

```python
[[0, 0, 0, 0, 10],
 [0, 1, 1, 1, 5],
 [1, 0, 0, 1, 8],
 [2, 0, 0, 0, 8],
 [1, 1, 1, 0, 5]]
```

Here is an example of an infeasible solution:

```python
[[0, 1, 1, 0, 5],
 [0, 0, 0, 0, 10],
 [1, 0, 0, 1, 8],
 [2, 0, 0, 0, 8],
 [1, 1, 1, 0, 5]]
```

The solution is infeasible because job 0, task 1 with sequence = 1 is scheduled on machine 0 before job 0, task 0 with sequence = 0.

To calculate the make span of a feasible solution (i.e. the cost) we calculate the max of (total run time + total wait time + total setup time) for each machine, where

* run time = task pieces / machine speed
* wait time = time a machine has to wait for a task with sequence < current task's sequence to be processed 
* setup time = set up time before processing the current task

For a more detailed description of how this works see the [pseudocode](https://github.com/mcfadd/Job_Shop_Schedule_Problem/wiki/Algorithms#tabu-search) or the [source code](https://github.com/mcfadd/Job_Shop_Schedule_Problem/blob/master/JSSP/solution/makespan.pyx).

A schedule for each machine is created by iterating over a solution while adding each job task to an excel worksheet for the machine specified in the operation (row).
