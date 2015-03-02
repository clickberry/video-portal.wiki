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

# Scheduler API
REST API is a conceptual part of ASP.NET Portal. General case of Portal Web API is a back-ends workflow management and coordination.

## Portal Middle-end REST API

API | Address | Description 
:--- | :--- | :--- 
[Tasks API](Tasks API) | /api/tasks | Provides back-end tasks management.
[Video Task API](Video Task API) | /api/tasks/{id}/video | Provides video task data retrieving. 
[Screenshot Task API](Screenshot Task API) | /api/tasks/{id}/screenshot | Provides screenshot task data retrieving.

## Portal Middle-end SignalR Hubs

API | Address | Description
:--- | :--- | :--- 
[Heartbeat API](Heartbeat API) | /signalr/ | Provides a back-end lifecycle management.

