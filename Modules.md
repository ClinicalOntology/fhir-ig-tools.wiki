# Modules
The IG Publisher project is divided into the following modules.  
* fhir-ig-api

    This module contains the interface definitions, excepctions, and POJO definitions that are shared.
 
* fhir-ig-common

   This module contains common services and utilities used by the other modules.

* fhir-ig-runner

  This is the runtime controller of the publisher.  It manages workflow and error handling.

* fhir-ig-validator

   This module implements the validator interface. It validates the correctness of FHIR resources, valuesets, and profiles.

* fhir-ig-publisher

   This module implements the publisher interface.  It creates HTML and other artifacts that are part of the publishing process.
* fhir-ig-tools

   This is the root module.  It contains the parent pom.xml that controls the versions of dependent libraries 


