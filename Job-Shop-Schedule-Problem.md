# Job Shop Schedule Problem Description

The specific JSSP problem this program attempts to solve is classified as the  
**Partial Flexible Job Shop Scheduling Problem With Sequence Dependent Setup Times**  
For more information see https://en.wikipedia.org/wiki/Job_shop_scheduling.

**Description**

Given m machines with different run speeds and n jobs which have a varying number of tasks that need to be completed, create a program that schedules the tasks from all jobs on the machines such that the completion time (i.e. make span) is minimized.

**Additional Information**  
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
* [jobTasks.csv](https://github.com/mcfadd/Job_Shop_Schedule_Problem/tree/master/data/data_set2/jobTasks.csv): Contains an ordered list of all job-tasks and their sequence numbers, usable machines, and pieces
* [machineRunSpeed.csv](https://github.com/mcfadd/Job_Shop_Schedule_Problem/blob/master/data/data_set2/machineRunSpeed.csv): Contains an ordered list of all machine run speeds
* [sequenceDependencyMatrix.csv](https://github.com/mcfadd/Job_Shop_Schedule_Problem/blob/master/data/data_set2/sequenceDependencyMatrix.csv): Contains a matrix of job-task setup times.  

The rows of sequenceDependencyMatrix.csv represent the current job-task in the form j_t where j is the job id and t is the task id. The columns represent the previous job-task. A matrix value at index (j_t, x_y) represents the setup time to schedule job-task j_t after job-task x_y on a machine. matrix values with the value -1 represent cases where the current job-task (row) would never be scheduled after the previous job-task (column).

It's important to note that the matrix in [data/data_set2/sequenceDependencyMatrix.csv](https://github.com/mcfadd/Job_Shop_Schedule_Problem/blob/master/data/data_set2/sequenceDependencyMatrix.csv) has some problems. For two tasks that are apart of the same job, it does not allow for a the current job-task with sequence >= previous job-task's sequence + 2 to be scheduled. This however is possible if you consider allow for wait time. That is, the machine(s) would wait until all the previous tasks are complete.

## Solution Formulation

We formulate a solution as a list of operations where and operation consists of jobId, taskId, sequence number, and machine for the task to run on. The order of the list determines the order in which the operations are scheduled.

For example, below is a feasible solution to a problem instance with 3 jobs, and 2 machine.  
Each row represents an operation in the form [jobId, taskId, sequence number, machine number, pieces].  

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

To calculate the make span of a feasible solution we calculate the max of (total run time + total wait time + total setup time) for each machine, where

* run time = task pieces / machine speed
* wait time = time a machine has to wait for a task with sequence < current task's sequence to be processed 
* setup time = set up time before processing the current task


To produce a schedule for each machine given a feasible solution, we iterate over the solution and add each job-task to a queue for the machine specified in the operation.