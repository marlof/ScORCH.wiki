## # Adding a new user to the group
If you wish to create new users use useradd. In this example we are adding the user bob:
$ useradd -g scorch bob                 # User is a member of scorch only

## Modifying a current user to be part of the group.
If you already have users you wish to make part of the group, use the usermod command. In this example we are adding user marc to the scorch group.

`$ usermod -g scorch marc			# Add scorch group to user`

The above will create the base directory automatically, but this could also be made manually and need to be changed to allow the scorch group to access files.

`$ chmod 750 ${dir_Base}			# Allow group read/execute`

Log in as the chosen system user, in this scenario the chosen system account is deploy.
Extract the tar file into the chosen directory into this directory and execute it for the first time as the system user.

`$ sudo -iu scorch			# Example`

`$ dir_Base=/opt/scorch		# Example`
`$ cd ${dir_Base}`
`$ tar xf escorch.1.9.0.tar`
`$ ${dir_Base}/scorch -install`
For an example of the directory structure layout see section 13.1 Example layout
