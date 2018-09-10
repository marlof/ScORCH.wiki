Plugins are functions that translate a simple template into a powerful set of instructions. They are essentially additional bash functions that are sourced just before they are used. This means that ScOrch does not need to be restarted if the plugins have been edited or new plugins have been added.

The benefit of creating plugins as functions like this is that they can be grouped into complex solutions; the plugin SP_APP-RESTART can simply call SP_APP-STOP and SP_APP-START or the SP_BUILD-SYSTEM can call plugins to start a VM, add middleware products, install an application and run a test suite.

Plugins can be downloaded from the ScOrch community or you can write your own plugins which you can share with the community or retain as your own intellectual property.

When created, the plugin name and the file has to start with a prefix of “SP_”. This is to distinguish ScOrch plugins from other potential files that may interfere with the smooth running of the main program.

An example plugin:

`1		SP_SAFEDEMO()`

`2		{`

`3		  GetVar -pattern "Pause" -name "PAUSE" -default "60"`

`4		  GetVar -pattern "Fail"  -name "FAIL"  -default "0"`

`5		  Task "hostname"`

`6		  Task "sleep ${PAUSE}"`

`7		  if [ ${FAIL} -ne 0 ] ; then`

`8		    Task "false"`

`9		  fi`

`10		}`

The plugin above is simply a bash function. It is stored as a separate file anywhere in the directory structure below the plugins directory. Two ScOrch functions calls shown above are:


•	GetVar	<params>	a way of passing specific run time parameters

•	Task <string>		that will add a specific task to a job

•	tryTask	| Try <string>	adds a task but will allow job to continue if task fails

•	pauseTask | Sleep n		run the sleep command for n number of seconds

•	breakTask | Manual <string>	force a break point for manual intervention
