# IdatElements - v2026.2.0

 ![](assets/images/Design-Logo-THS-deutsch-271-padding.png) 

 
 2026.2.0 - ci-build  

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **IdatElements**

## CodeSystem: IdatElements 

| | |
| :--- | :--- |
| *Official URL*:https://ths-greifswald.de/fhir/CodeSystem/dispatcher/IdatElements | *Version*:2026.2.0 |
| Active as of 2025-06-12 | *Computable Name*:IdatElements |
| **Copyright/Legal**: Copyright 2020-2025 Unabhängige Treuhandstelle der Universitätsmedizin Greifswald | |

 
Element names for use in $requestTasks operation. 

 This Code system is referenced in the content logical definition of the following value sets: 

* [IdatElements](ValueSet-IdatElementsVS.md)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "IdatElementsCS",
  "url" : "https://ths-greifswald.de/fhir/CodeSystem/dispatcher/IdatElements",
  "version" : "2026.2.0",
  "name" : "IdatElements",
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
  "description" : "Element names for use in $requestTasks operation.",
  "copyright" : "Copyright 2020-2025 Unabhängige Treuhandstelle der Universitätsmedizin Greifswald",
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 15,
  "concept" : [{
    "code" : "given",
    "display" : "Vorname"
  },
  {
    "code" : "family",
    "display" : "Nachname"
  },
  {
    "code" : "prefix",
    "display" : "Namens-Präfix"
  },
  {
    "code" : "suffix",
    "display" : "Namens-Suffix"
  },
  {
    "code" : "birthdate",
    "display" : "Geburtsdatum"
  },
  {
    "code" : "gender",
    "display" : "Geschlecht"
  },
  {
    "code" : "address-line",
    "display" : "Straße, Hausnummer, Postfach"
  },
  {
    "code" : "address-city",
    "display" : "Ort"
  },
  {
    "code" : "address-postalcode",
    "display" : "Postleitzahl"
  },
  {
    "code" : "birthplace",
    "display" : "Geburtsort"
  },
  {
    "code" : "maidenname",
    "display" : "Geburtsname"
  },
  {
    "code" : "degree",
    "display" : "akademischer Titel"
  },
  {
    "code" : "language",
    "display" : "(Mutter-)Sprache"
  },
  {
    "code" : "nationality",
    "display" : "Staatsangehörigkeit"
  },
  {
    "code" : "maritalstatus",
    "display" : "Familienstand"
  }]
}

```
