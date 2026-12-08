# SaveAction - v2026.2.0

 ![](assets/images/Design-Logo-THS-deutsch-271-padding.png) 

 
 2026.2.0 - ci-build  

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **SaveAction**

## CodeSystem: SaveAction 

| | |
| :--- | :--- |
| *Official URL*:https://ths-greifswald.de/fhir/CodeSystem/epix/SaveAction | *Version*:2026.2.0 |
| Active as of 2025-06-12 | *Computable Name*:SaveAction |
| **Copyright/Legal**: Copyright 2020-2025 Unabhängige Treuhandstelle der Universitätsmedizin Greifswald | |

 
Possible save actions in the context of adding patient identities. 

 This Code system is referenced in the content logical definition of the following value sets: 

* [SaveAction](ValueSet-SaveActionVS.md)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "SaveActionCS",
  "url" : "https://ths-greifswald.de/fhir/CodeSystem/epix/SaveAction",
  "version" : "2026.2.0",
  "name" : "SaveAction",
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
  "description" : "Possible save actions in the context of adding patient identities.",
  "copyright" : "Copyright 2020-2025 Unabhängige Treuhandstelle der Universitätsmedizin Greifswald",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "DONT_SAVE",
    "display" : "don't save"
  },
  {
    "code" : "DONT_SAVE_ON_PERFECT_MATCH",
    "display" : "don't save on perfect match"
  },
  {
    "code" : "DONT_SAVE_ON_PERFECT_MATCH_EXCEPT_CONTACTS",
    "display" : "don't save on perfect match except contacts"
  },
  {
    "code" : "SAVE_ALL",
    "display" : "save all"
  }]
}

```
