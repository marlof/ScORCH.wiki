# ScORCH

## The system administrator's orchestration tool.

www.autoscorch.com

So you've managed to get most of your working day and converted lots of regular actions into automation scripts. What you need now is a way of making them run in a controlled, repeatable, consistent and predictable manner.

ScORCH is a customisable light weight orchestration tool designed by a former system administrator who has worked in both financial and government sectors. Working with a couple of other previous system administrators, features of the tool have come from years of experience working across the DevOps boundaries and been refined. It is a DevOps tool that was created before the mantra of DevOps had even been defined and as one of the people who has used the tool has said, "ScORCH is elegant in is simplicity and it goes hand in hand with my current methods". 

Keep using your current methods! ScORCH is agnostic of the framework you use for commissioning new VMs. It doesnt care if you want to use Puppet for managing your infrastructure or Ansible for deploying your applications or containers. What is does allow you to do is bring the best off those products together. 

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
* Link the front end to a self service page (fewer callouts, more out-of-hour deployments)
* Logs details of all requests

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