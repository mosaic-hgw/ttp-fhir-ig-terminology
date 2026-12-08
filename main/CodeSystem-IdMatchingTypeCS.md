# IdMatchingType - v2026.2.0

 ![](assets/images/Design-Logo-THS-deutsch-271-padding.png) 

 
 2026.2.0 - ci-build  

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **IdMatchingType**

## CodeSystem: IdMatchingType 

| | |
| :--- | :--- |
| *Official URL*:https://ths-greifswald.de/fhir/CodeSystem/gics/IdMatchingType | *Version*:2026.2.0 |
| Active as of 2025-06-12 | *Computable Name*:IdMatchingType |
| **Copyright/Legal**: Copyright 2020-2025 Unabhängige Treuhandstelle der Universitätsmedizin Greifswald | |

 
ID matching types used in consent management 

 This Code system is referenced in the content logical definition of the following value sets: 

* [IdMatchingType](ValueSet-IdMatchingTypeVS.md)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "IdMatchingTypeCS",
  "url" : "https://ths-greifswald.de/fhir/CodeSystem/gics/IdMatchingType",
  "version" : "2026.2.0",
  "name" : "IdMatchingType",
  "status" : "active",
  "experimental" : false,
  "date" : "2025-06-12",
  "publisher" : "Independent Trusted Third Party of the University Medicine Greifswald",
  "contact" : [{
    "name" : "Independent Trusted Third Party of the University Medicine Greifswald",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.ths-greifswald.de/"
    }]
  }],
  "description" : "ID matching types used in consent management",
  "copyright" : "Copyright 2020-2025 Unabhängige Treuhandstelle der Universitätsmedizin Greifswald",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 3,
  "concept" : [{
    "code" : "AT_LEAST_ALL",
    "display" : "at least all"
  },
  {
    "code" : "AT_LEAST_ONE",
    "display" : "at least one"
  },
  {
    "code" : "EXACT",
    "display" : "exact"
  }]
}

```
