Log in as the chosen system user. In this example the group user is scorch.
Decide on a scorch base directory

`$ dir_Base=/opt/scorch           # Example`

Create the base directory

`$ mkdir ${dir_Base}`

`$ cd ${dir_Base}`

Copy the openscorch file into this directory and execute it for the first time as the system user.

`$ ${dir_Base}/openscorch -install`


Running install creates a number of directories detail in the Directory Structure section.

## str_Group
There is a new group feature (available from 1.54) to overcome a requirement for all users to be in the same primary group. If you wish to use ScOrch for collaboration work, chose a group by un-commenting out the export str_Group line in the main `scorch` progrm

`vi openscorch`

`/str_Group=`

Then

`# Uncomment for group directory and file creation`

`export str_Group=scorch`
