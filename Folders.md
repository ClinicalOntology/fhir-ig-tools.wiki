# Directory Structure

* Root folder
    * application.properties -- file containing user changeable configuration options
    * resources -- folder containing all resources and profile information
         * project folders -- one or more folders containing sets of profiles and resources.  The names of these folders are the project names.
    * artifacts -- folder containing all generated artifacts.  It is safe to remove this folder when starting the publish process
         * project folders -- generated folders mirroring the the resources/project folders with generated artifacts.
    * config -- folder containing static configuration related files such as html templates, etc.  
