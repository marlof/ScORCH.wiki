When a job is queued, the dispatcher is responsible for checking that the environment queue is empty before putting the job into a start state for the users session to initiate. The dispatcher does not start jobs, it only tells sessions that their jobs can now be run.

Enterprise Feature

If a job has a rules file to process, scorch will first move the job into the PENDING state. The dispatcher will also check the status of all the prerequisites. When each prerequisite has been met, the job will be moved into the queued directory and then be processed in the normal manner.

    ` scorch [1.10]|D:113044|        6%|Enterprise|                     09/22/15 07:06:08`

    `---RUNNING-------------------------------------------------------------------------`

       `1 |289.B.2|DEMO-HOSTNAME|NO-ENV|NO-REL|    sleep 60 >> "${file_Log}" 2>&1;`
    
    `---PENDING-------------------------------------------------------------------------`
    
    `R  2 |289.DEM|DEMO-HOSTNAME|NO-ENV|NO-REL| Pending Parents[2]`
    
    `---QUEUED--------------------------------------------------------------------------`

       `3 |289.A.1|DEMO-RANDOM|NO-ENV|NO-REL|scorch:150922-070558 Resuming from task 2`
    
    `====================================================================================
    New | Lock | Unqueue | Pause | MOTD | Tasks | CSV | eXit :`

In this scenario, the pending job is waiting for the other two jobs to complete before it can leave the pending state and join the QUEUED state. Once the prerequisites are met, the job with rules can continue.

` scorch [1.10]|      D:113044|        6%|Enterprise|               09/22/15 07:17:49`
`---RUNNING-------------------------------------------------------------------------`
`R 1 |289.DEM| DEMO-HOSTNAME| NO-ENV| NO-REL|    sleep 60 >> "${file_Log}" 2>&1;`
`---COMPLETED-----------------------------------------------------------------------`
  `2 |289.A.1|   DEMO-RANDOM| NO-ENV| NO-REL|scorch:150922-071735 Tasks[2] Failures[1`
  `3 |289.B.2| DEMO-HOSTNAME| NO-ENV| NO-REL|scorch:150922-070617 Tasks[5] Failures[0`
`=====================================================================================`
 `New | Lock | Pause | MOTD | Tasks | CSV | eXit :`
