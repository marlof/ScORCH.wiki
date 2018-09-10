## Info bar
The info bar is the very first line of output. It contains the name and the version of the program being run, the Dispatcher process id, the license type (Open or Enterprise) and a date.
`<Program name> [<version>]|D:<dispatch PID>|OpenScorch/Enterprise|  <date time[dd/mm/yy hh:mm:ss]>`
## Job details
The job details area is a numbered list of jobs to view.

`<selection number> | <Label> | <Action> | <Environment> | <Release version> | <last line of log>`

**Selection Number [system generated]**
The selection number is used to go to another menu specific to that job. Note that job numbering may change if you select a transition first then expect the job to be at the same number as only jobs that can only be applied by the chosen transition as shown on the next screen.

**Ticket [optional]**
This is used as a reference number and may be a ticketing system number. This can be used to reference the original ticket and used in any APIs for updating. if a ticket is specified in the template, the ticket number is shown here. If no ticket is passed then an internal job identifier is shown. The ticket can be useful when grouping jobs or when setting prerequisite jobs.

**Action [required]**
The action relates directly to the plugin that is used to create the list of Tasks.

**Environment [optional]**
This field is optional and can be used to affect to signal to the plugin which environment the job will be run on. Example would be the system test environment might only have 3 servers to action the task against whereas the performance test server may have 10 servers to action against. (optional)

**Release Version [optional]**
Release number or version number.

**Log file [system generated]**
The last line of the log file is displayed in the remainder of the space available.
