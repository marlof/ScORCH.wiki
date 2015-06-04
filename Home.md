# ScORCH

## The system administrator's orchestration tool.

So you've managed to get most of your working day and converted lots of regular actions into automation scripts. What you need now is a way of making them run in a controlled, repeatable, consistent and predictable manner.

ScORCH is a customisable light weight orchestration tool designed by a former system administrator. Working with a couple of other previous system administrators, features of the tools have come from years of experience and been refined. A DevOps tool before the mantra of DevOps had even been defined.

If you are responsible for deploying application components for a number of services across 

### Productivity
* Scheduling orchestration tool to manage and execute automated deployments
* Manage concurrent jobs to multiple environments and services
* Faster turnaround after failures fixed

### Collaboration
* Team based dashboard
* Open and transparent
* Collaborative issue resolution and job resumption after failures

### Integration
* Agnostic of back-end deployment frameworks
* Links to ticketing systems
* Link the front end to a web page meaning fewer callouts, more out-of-hour deployments
* Logs details or all requests

### CSI
* More service improvements
* More accurate estimating
* Reporting targets areas for improvement 

Functions

    # scorch
      ------> fn_LoadFunctions
    # Scorch_ANSI
    # Scorch_Authorisation
      ------> fn_CheckAuth        	Stubbed
    # Scorch_JobHandler
      ------> fn_JobHeader
      ------> fn_JobFooter          Improve completed message to take into account failures and log info
      ------> fn_NewJob
      ------> fn_GetRequest       	Requires: file and CI
      ------> fn_ProcessRequest  	Issue with Mac (debian) awk and Case Sensitive search
      ------> Task
      ------> GetVar
      ------> fn_Transition
      ------> fn_GetJobID
      ------> fn_ExtractPairs
    # Scorch_Dispatcher
      ------> fn_Dispatcher         Requires: Enhanced previous run check and deadlock prevention
      ------> fn_CheckDispatcher    Requires: ps improvement (ps not providing full in on cygwin)
      ------> fn_RunJobs            Requires: deadlock prevention, orphaned job clean up
    # Scorch_Layout
      ------> fn_SetLayout
      ------> fn_ShowTop
      ------> fn_ShowLine
      ------> fn_ShowJobs		    
      ------> fn_ShowTasks
      ------> fn_ContextMenu
    # Scorch_Manager
      ------> fn_Manager
    # Scorch_MOTD
      ------> fn_DisplayMOTD
      ------> fn_EditMOTD
    # Scorch_SetUp
      ------> fn_CheckSetup
      ------> fn_Help
      ------> fn_HouseKeeping		
      ------> fn_GetAnswer		    
      ------> fn_Range
      ------> fn_CreateFile         
      ------> fn_PressEnter         