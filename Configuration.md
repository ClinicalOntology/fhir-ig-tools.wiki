# Configuration

The IG Publisher uses standard application properties used in Spring the Spring framework.  Multiple files are combined to define the application properties used by the publisher.  These files are: (Listed by order of priority)
* Command line arguments.  Technically this is not a file, but has the highest priority for defining properties.  The syntax of the command line options are '--' followed by the property path followed by the value.  
    * For example: `--ig.project=acog` would set the `ig.propect` property to `acog`.
* application.properties.   This file resides in the root folder of the ig publisher.   This file is the only user editable properties configuration file.  Normally this file would contain all the user properties used by the publisher.
* YAML files that reside in the project source code.  These files are never modified by end users but may be overridden by the contents of the `application.properties` file or command line arguments.
    * `application-common.yml` -- defines common properties used by all modules.
    * `application-publisher.yml` -- defined properties used by the publisher module
    * `application-validator.yml` -- defined properties used by the validator module
    * `application.yml` -- the root controlling configuration file.  
    * `application-dev.yml`  -- properties unique to the 'dev' development phase.
    * `application-test.yml` -- properties unique to the 'test' or 'qa' development phase.
    * `application-prod.yml` -- properties unique to the 'prod' development phase. 