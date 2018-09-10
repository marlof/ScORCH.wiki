The file name of each job

        If there is no LABEL defined, the str_Label is set to the ACTION

`        file_Job=	${str_JobPrefix}`

		`${TICKET}_`

		`${int_JobID}.`

		`${str_Label}.`

		`${int_JobCount}_`

		`${str_Call}_`

		`${ENVIRONMENT}_`

		`${RELEASE}`



Each ScOrch job has the same basic structure. A ScOrch header, containing the creation details of the job, job and directory settings, a check return code function followed by a group of numbered task functions and a footer which controls the running of each task. Finally, there is an audit area containing the template that was used to create the job as well as audit run details.
