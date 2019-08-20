# Overview
The IG Publisher is a tool that creates an implementation guide for a set of FHIR resources and profiles.  The IG is a set of HTML files that can be posted on a web server as documentation for the FHIR resources and profiles.

The IG Publisher provides a uniform build structure in that it expects a standard folder structure to define the parameters and inputs to the publishing process.   The folder structure is defined in [[this document set|folders]].  In typical build scenarios, the structure definition files need be put in the appropriate folder and the publisher is run from the root folder and everything simply works.

There are a variety of configuration options that allow the publishing process to be tailored to specific needs.  The configuration options are defined [[here.|configuration]]