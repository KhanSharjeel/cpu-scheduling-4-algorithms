# CPU Scheduling Lab

An offline browser simulator that compares four CPU scheduling policies on the same workload.

- **FCFS** runs ready processes in arrival order.
- **SJF** runs the ready process with the shortest CPU burst.
- **Priority** runs the ready process with the lowest priority number.
- **Round Robin** gives each process up to one quantum per CPU turn.

## Run locally

Open `index.html` in a browser. Set the process arrival and burst times, then select **Run all four**. Select a policy to see its Gantt timeline, ready-queue walkthrough, and the waiting and turnaround calculations for each process.

The default example has three processes with burst times 3, 2, and 4, all arriving at time 0. SJF has the lowest average waiting and turnaround times for that workload.

## Implementation

The standalone HTML file embeds the browser interface and the compiled Dart scheduler. It runs offline without a build step.
