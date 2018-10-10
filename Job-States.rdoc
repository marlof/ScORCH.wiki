All running jobs can be found in the running directory, all failed jobs can be found in the failed directory and so on. Each job is responsible for moving itself from the start state.

Each task in the job file is checked for a return code and all the tasks will either complete, in which case, the file link is moved into the completed directory, or a specific task in the job will fail and the job is moved to the failed directory.


### States

    STATE		Process control into state	Process control out of state

    Completed	JOB				fn_HouseKeeping

    Deleted		fn_HouseKeeping			fn_HouseKeeping

    Failed		JOB, Rules engine		User

    Fixing		User				User

    New		User, external process		User

    Pending		Rules Engine			fn_Dispatcher

    Queued		User, fn_ProcessRequest		fn_Dispatcher

    Running		JOB				JOB

    Started		fn_Dispatcher			JOB

    Superseded	fn_ProcessRequest		User
