# The Botswana Health Information Exchange

## Architecture
![image](https://user-images.githubusercontent.com/711826/229021598-069441db-49b5-4924-9d93-84ff9d1dec4b.png)

## HIE Component Overview

### Interoperability Layer: OpenHIM
![image](https://user-images.githubusercontent.com/711826/228952645-2185965b-ade0-46e8-9b6e-48b317c69cbd.png)

OpenHIE Specs: https://guides.ohie.org/arch-spec/openhie-component-specifications-1/openhie-interoperability-layer-iol 
Implementation: 
https://github.com/jembi/openhim-console
https://github.com/jembi/openhim-core-js

Test Server: https://hie-pilot.gov.bw/

### Client Registry: OpenCR
![image](https://user-images.githubusercontent.com/711826/228952170-ebd678e0-5183-4e23-b511-cf5d1c06121a.png)

- OpenHIE Specs: https://guides.ohie.org/arch-spec/openhie-component-specifications-1/client-registry
- Implementation: https://github.com/intrahealth/client-registry
- Test Server: https://hie-pilot.gov.bw/crux/

Core Function: 
- Maintain a central registry of patients and their demographics
- Maintain cross-references between patient identities 

The Client Registry (CR) manages cross-referencing between Patient identities from various systems. For the initial phases of the Botswana HIE, we're utilizing the CR for the following two workflows:
   1. Patient Identity validation with national civil registration systems. 
   2. Management of patient identity across IPMS, PIMS, and OpenMRS-based centralized EMR.  

The CR receives true representations of patient records from various client systems in the form of FHIR `Patient` resources, and maintains links between the records that represent the same identity. The Client Registry has the ability to automatically match patients based on pre-defined deterministic and probabilistic decision rules, and also to mark potential matches for future human adjudication. 

The CR has a simple UI that would be utilized strictly by high-level administration to manage human adjudication. 

The majority of the CR functionality is accessed through it's API service layer, which is secured and managed by OpenHIM. OpenCR runs as a [OpenHIM Mediator](http://openhim.org/docs/user-guide/mediators/).

### Shared Health Record: SHR
https://github.com/I-TECH-UW/shared-health-record

### Terminology Service: Open Concept Lab
https://github.com/OpenConceptLab/oclapi2
https://github.com/OpenConceptLab/oclweb2

## Client Systems

### PIMS
EMR System

### IPMS
EMR and LIS System

### Centralized EMR
OpenMRS-based EMR System 

## Other Tools and Services

### HL7-FHIR Translation Service
https://github.com/I-TECH-UW/openhim-mediator-fhir-converter

Conversion utility running as an OpenHIM Mediator

### Omang / BDRS / Immigration API Services

https://github.com/I-TECH-UW/OmangSVC

API Layer for Registry Services

### Concept Mapping Utility
This utility receives jobs through a Kafka topic and utilizes the Terminology Service to translate between PIMS, IPMS, and OpenMRS codes and terminologies. 

### Location Mapping Utility
This utility is triggered by BW-specific workflows and is synchronized by Kafka. 

This utility is able to access the official Facility codes that the MOH uses through the MFL API. 

This utility is used to maintain and utilize mappings between the MFL facility list and the IPMS facility mnemonics. Such mappings are required for the laboratory workflows to properly route lab orders coming from PIMS and the OpenMRS EMR to the right facility code in IPMS. 

## Workflows

### Patient Identity Workflows
- https://profiles.ihe.net/ITI/PIXm/index.html
- https://profiles.ihe.net/ITI/PDQm/index.html

### Laboratory Workflows
- https://b-techbw.github.io/bw-lab-ig/

