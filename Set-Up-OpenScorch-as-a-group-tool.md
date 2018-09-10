Log in as the chosen system user. In this example the group user is scorch.
Decide on a scorch base directory

`$ dir_Base=/opt/scorch           # Example`

Create the base directory

`$ mkdir ${dir_Base}`

`$ cd ${dir_Base}`

Copy the openscorch file into this directory and execute it for the first time as the system user.

`$ ${dir_Base}/openscorch -install`


Running install creates a number of directories detail in the Directory Structure section.
