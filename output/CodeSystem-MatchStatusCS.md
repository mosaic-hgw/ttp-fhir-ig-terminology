# MatchStatus - v2026.2.0

 ![](assets/images/Design-Logo-THS-deutsch-271-padding.png) 

 
 2026.2.0 - ci-build  

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **MatchStatus**

## CodeSystem: MatchStatus 

| | |
| :--- | :--- |
| *Official URL*:https://ths-greifswald.de/fhir/CodeSystem/epix/MatchStatus | *Version*:2026.2.0 |
| Active as of 2025-06-12 | *Computable Name*:MatchStatus |
| **Copyright/Legal**: Copyright 2020-2025 Unabhängige Treuhandstelle der Universitätsmedizin Greifswald | |

 
Possible match statuses in the context of adding patient identities. 

 This Code system is referenced in the content logical definition of the following value sets: 

* [MatchStatus](ValueSet-MatchStatusVS.md)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "MatchStatusCS",
  "url" : "https://ths-greifswald.de/fhir/CodeSystem/epix/MatchStatus",
  "version" : "2026.2.0",
  "name" : "MatchStatus",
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
  "description" : "Possible match statuses in the context of adding patient identities.",
  "copyright" : "Copyright 2020-2025 Unabhängige Treuhandstelle der Universitätsmedizin Greifswald",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 8,
  "concept" : [{
    "code" : "EXTERNAL_MATCH",
    "display" : "external match"
  },
  {
    "code" : "MATCH",
    "display" : "match"
  },
  {
    "code" : "MATCH_ERROR",
    "display" : "match error"
  },
  {
    "code" : "MULTIPLE_MATCH",
    "display" : "multiple match"
  },
  {
    "code" : "NO_MATCH",
    "display" : "no match"
  },
  {
    "code" : "PERFECT_MATCH",
    "display" : "perfect match"
  },
  {
    "code" : "PERFECT_MATCH_WITH_UPDATE",
    "display" : "perfect match with update"
  },
  {
    "code" : "POSSIBLE_MATCH",
    "display" : "possible match"
  }]
}

```
