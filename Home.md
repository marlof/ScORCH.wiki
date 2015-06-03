# ScORCH

## The system administrator's orchestration tool.

So you've managed to get most of your working day converted into automation scripts. What you need now is a way of making them run in a controlled, repeatable, consistent and predictable manner.

ScORCH is a customisable light weight orchestration tool designed by a former system administrator. Working with a couple of other previous system administrators, the tools features have been refined over a number of years and was a DevOps tools before the mantra of DevOps had even been defined.


    #####  ####  ####  #####   #### #    #
   #     #     #    # #    # #     #    #
   ###  #     #    # #####  #     ######
     # #     #    # #   #  #     #    #
#####  ####  ####  #    #  #### #    #

scorch
  ------> fn_LoadFunctions
    # Scorch_ANSI
				
    # Scorch_Authorisation  
      ------> fn_CheckAuth        	Stubbed
    # Scorch_JobHandler
      ------> fn_JobHeader
      ------> fn_JobFooter
      ------> fn_NewJob
      ------> fn_GetRequest       	OK for interactive - needs file and file for CI
      ------> fn_ProcessRequest  	issue with Mac awk and Case Sensitive search
      ------> Task
      ------> GetVar
      ------> fn_Transition
      ------> fn_GetJobID
      ------> fn_ExtractPairs
    # Scorch_Dispatcher
	  ------> fn_Dispatcher         Needs lock checks
	  ------> fn_CheckDispatcher  	Needs enhancing
 	  ------> fn_RunJobs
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

