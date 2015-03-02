# Overview
This is Portal Middle-end documentation section.

* [Scheduler](#scheduler)
* [Scheduler API](#scheduler-api)

# Scheduler
Scheduler workflow is represented on the following task processing state diagram.

![](../blob/master/wiki/images/middle-end/middle-end-diagram.png?raw=true)

Code | State | Description 
:--- | :--- | :--- 
0 | Waiting | Newly created task.
1 | Reserved | Task was reserved for a back-end. 
2 | Processing | Task is processing by a back-end. 
4 | Completed | Task has been completed. 
5 | Failed | Task processing has failed. 
6 | Cancelled | Task processing was cancelled by administrator. 
7 | Corrupted | Task has failed twice. 
8 | Deleted | Video of processing task has been deleted. 
