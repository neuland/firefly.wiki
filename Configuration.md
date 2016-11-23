Configuration is done in the ```locale.properties``` file located in the hybris config folder.

 ```properties
    # Start update on system start automatically.
    firefly.migrationOnStartup=false
    
    # If set to true, no update will be triggered if the current version of the items.xml or hmc.xml 
    # has been used during an update before. Use this on your local dev enviroment to prevent updates 
    # after changing the branch.
    firefly.relaxedMode=false
 ```
