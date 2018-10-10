Note: Although the variables are available at ScOrch plugin run time, the variables may not always contain a value.
Values set in the template

    FROM string expected content is the requestors name if "FROM" was found in the template (eaxmple from and email)

    SENT string - expected content is the date the request was made (example is from an email)

    ACTION string - containing the name of a plugin (excluding the SP_ prefix)

    ACTION_LIST list - if more that one action was specified

    RELEASE string - containing the Release details

    ENVIRONMENT string - environment 

    ENVIRONMENT_LIST list - environment list

    TYPE string - expected use for FULL, PARTIAL, PATCH ( a type of deployment to allow granularity within the action)

    TICKET string - a unique ticket number for the group of actions requested

    LABEL string - a nice ticket number 

    str_EachRule string - Rule from rule list

    PARENT_LIST list - List or prerequisite jobs
