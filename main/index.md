# Implementation Guide Terminology - v2026.2.0

 ![](assets/images/Design-Logo-THS-deutsch-271-padding.png) 

 
 2026.2.0 - ci-build  

* [**Table of Contents**](toc.md)
* **Implementation Guide Terminology**

## Implementation Guide Terminology

| | |
| :--- | :--- |
| *Official URL*:https://ths-greifswald.de/fhir/terminology/ImplementationGuide/ths-greifswald.ttp-fhir-gw.terminology | *Version*:2026.2.0 |
| Active as of 2026-12-08 | *Computable Name*:IG TTP-FHIR Gateway Terminologie |

### Unterstützende Terminologien für das TTP-FHIR Gateway

Stand 04.02.2026

Die Softwarelösungen E-PIX, gPAS und gICS werden in zahlreichen Forschungseinrichtungen und Projekten für die Realisierung von Treuhandstellen-Services (THS) eingesetzt. Um die Verwendung dieser Lösungen in FHIR-basierten Infrastrukturen zu unterstützen, werden ausgewählte THS-Funktionalitäten in durch FHIR-basierte Operations, Profile, Erweiterungen und Terminologien realisiert.

Diese werden in entsprechenden [Implementierungsleitfäden](https://www.ths-greifswald.de/fhir) themenspezifisch beschrieben und zahlreiche Details erläutert.

Der vorliegende **Implementation Guide Terminologie** setzt den Fokus auf CodeSysteme und ValueSets, die für die Implementation Guides von [E-PIX](https://www.ths-greifswald.de/e-pix/fhir), [gPAS](https://www.ths-greifswald.de/gpas/fhir), [gICS](https://www.ths-greifswald.de/gics/fhir) und [Übergreifende Schnittstellen](https://www.ths-greifswald.de/fhir/ig/uebergreifende-schnittstellen) relevant sind.

 ![](assets/images/fhirgw-concept.png) 

##### Package

Das automatisch erzeugte Package (TGZ) steht als Download zur Verfügung unter: [Link](package.tgz).

##### Implementierung

Peter Penndorf, Martin Bialke, Christoper Hampf, Frank Michael Moser

##### Autoren

Martin Bialke, Stefan Lang

##### Kontakt

kontakt-ths (at) med.uni-greifswald.de



## Resource Content

```json
{
  "resourceType" : "ImplementationGuide",
  "id" : "ths-greifswald.ttp-fhir-gw.terminology",
  "url" : "https://ths-greifswald.de/fhir/terminology/ImplementationGuide/ths-greifswald.ttp-fhir-gw.terminology",
  "version" : "2026.2.0",
  "name" : "IG TTP-FHIR Gateway Terminologie",
  "status" : "active",
  "date" : "2026-12-08T14:24:46+00:00",
  "publisher" : "Independent Trusted Third Party of the University Medicine Greifswald",
  "contact" : [{
    "name" : "Independent Trusted Third Party of the University Medicine Greifswald",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.ths-greifswald.de/"
    }]
  }],
  "packageId" : "ths-greifswald.ttp-fhir-gw.terminology",
  "license" : "CC0-1.0",
  "fhirVersion" : ["4.0.1"],
  "dependsOn" : [{
    "id" : "hl7tx",
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/implementationguide-dependency-comment",
      "valueMarkdown" : "Automatically added as a dependency - all IGs depend on HL7 Terminology"
    }],
    "uri" : "http://terminology.hl7.org/ImplementationGuide/hl7.terminology",
    "packageId" : "hl7.terminology.r4",
    "version" : "7.5.0"
  },
  {
    "id" : "hl7ext",
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/implementationguide-dependency-comment",
      "valueMarkdown" : "Automatically added as a dependency - all IGs depend on the HL7 Extension Pack"
    }],
    "uri" : "http://hl7.org/fhir/extensions/ImplementationGuide/hl7.fhir.uv.extensions",
    "packageId" : "hl7.fhir.uv.extensions.r4",
    "version" : "5.4.1"
  }],
  "definition" : {
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-internal-dependency",
      "valueCode" : "hl7.fhir.uv.tools.r4#1.3.1"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "copyrightyear"
      },
      {
        "url" : "value",
        "valueString" : "2021+"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "releaselabel"
      },
      {
        "url" : "value",
        "valueString" : "ci-build"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "autoload-resources"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid"
      },
      {
        "url" : "value",
        "valueString" : "template/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid"
      },
      {
        "url" : "value",
        "valueString" : "input/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-qa"
      },
      {
        "url" : "value",
        "valueString" : "temp/qa"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-temp"
      },
      {
        "url" : "value",
        "valueString" : "temp/pages"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-output"
      },
      {
        "url" : "value",
        "valueString" : "output"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-suppressed-warnings"
      },
      {
        "url" : "value",
        "valueString" : "input/ignoreWarnings.txt"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-history"
      },
      {
        "url" : "value",
        "valueString" : "https://ths-greifswald.de/fhir/terminology/history.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-html"
      },
      {
        "url" : "value",
        "valueString" : "template-page.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-md"
      },
      {
        "url" : "value",
        "valueString" : "template-page-md.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-contact"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-context"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-copyright"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-jurisdiction"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-license"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-publisher"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-version"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-wg"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "active-tables"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "fmm-definition"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/fhir/versions.html#maturity"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "propagate-status"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludelogbinaryformat"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "tabbed-snapshots"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    }],
    "resource" : [{
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-BloomfilterTypeVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/BloomfilterTypeVS"
      },
      "name" : "BloomfilterType",
      "description" : "Types of Bloomfilters. (DRAFT)",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-BloomfilterTypeCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/BloomfilterTypeCS"
      },
      "name" : "BloomfilterType",
      "description" : "Types of Bloomfilters.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentComponentTypeVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentComponentTypeVS"
      },
      "name" : "ConsentComponentType",
      "description" : "Types of consent components relevant to gICS for differentiation as a search criterion",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ConsentComponentTypeCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ConsentComponentTypeCS"
      },
      "name" : "ConsentComponentType",
      "description" : "Typen der für gICS relevanten Consent-Componenten zur Unterscheidung als Suchkriterium",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentPolicyActionVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentPolicyActionVS"
      },
      "name" : "ConsentPolicyAction",
      "description" : "Extensible description of the permissible (data processing-) action resulting from consented module or policy.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ConsentPolicyActionCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ConsentPolicyActionCS"
      },
      "name" : "ConsentPolicyAction",
      "description" : "Extensible description of the permissible (data processing-) action resulting from consented module or policy.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentPolicyActorVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentPolicyActorVS"
      },
      "name" : "ConsentPolicyActor",
      "description" : "Expandable categorisation of consumer/requestor of a consent enforcement request related to a specific consent component (e.g. policy or module)",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ConsentPolicyActorCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ConsentPolicyActorCS"
      },
      "name" : "ConsentPolicyActor",
      "description" : "Expandable categorisation of consumer/requestor of a consent enforcement request  related to a specific consent component (e.g. policy or module)",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentPolicyClassVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentPolicyClassVS"
      },
      "name" : "ConsentPolicyClass",
      "description" : "Extensible description of the application perspective of a ConsentPolicy (e.g. selected data view 'IDAT')",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ConsentPolicyClassCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ConsentPolicyClassCS"
      },
      "name" : "ConsentPolicyClass",
      "description" : "Extensible description of the application perspective of a ConsentPolicy (e.g. selected data view 'IDAT')",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentPolicyPurposeVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentPolicyPurposeVS"
      },
      "name" : "ConsentPolicyPurpose",
      "description" : "Expandable specification of the application context and/or scope of a consent policy or module",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ConsentPolicyPurposeCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ConsentPolicyPurposeCS"
      },
      "name" : "ConsentPolicyPurpose",
      "description" : "Expandable specification of the application context and/or scope of a consent policy or module",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusVS"
      },
      "name" : "ConsentStatus",
      "description" : "consent states are used to depict the participant’s will. Therefore, documentation should allow different status values. Further details from https://doi.org/10.1186/s12967-020-02457-y",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-ConsentStatusCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/ConsentStatusCS"
      },
      "name" : "ConsentStatus",
      "description" : " consent states are used to depict the participant’s will. Therefore, documentation should allow different status values. Further details from https://doi.org/10.1186/s12967-020-02457-y",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusConsentFullValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusConsentFullValuesVS"
      },
      "name" : "ConsentStatusConsentFullValues",
      "description" : "consent states - subset CONSENT documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusConsentOptOutFullValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusConsentOptOutFullValuesVS"
      },
      "name" : "ConsentStatusConsentOptOutFullValues",
      "description" : "consent states - subset OPT-OUT-CONSENT documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusConsentOptOutShortValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusConsentOptOutShortValuesVS"
      },
      "name" : "ConsentStatusConsentOptOutShortValues",
      "description" : "consent states - minimal subset OPT-OUT-CONSENT documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusConsentShortValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusConsentShortValuesVS"
      },
      "name" : "ConsentStatusConsentShortValues",
      "description" : "consent states - minimal subset CONSENT documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusObjectionFullValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusObjectionFullValuesVS"
      },
      "name" : "ConsentStatusObjectionFullValues",
      "description" : "consent states - subset OBJECTION documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusObjectionShortValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusObjectionShortValuesVS"
      },
      "name" : "ConsentStatusObjectionShortValues",
      "description" : "consent states - minimal subset OBJECTION documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusRefusalFullValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusRefusalFullValuesVS"
      },
      "name" : "ConsentStatusRefusalFullValues",
      "description" : "consent states - subset REFUSAL documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusRefusalShortValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusRefusalShortValuesVS"
      },
      "name" : "ConsentStatusRefusalShortValues",
      "description" : "consent states - minimal subset REFUSAL documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusWithdrawalFullValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusWithdrawalFullValuesVS"
      },
      "name" : "ConsentStatusWithdrawalFullValues",
      "description" : "consent states - subset WITHDRAWAL documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-ConsentStatusWithdrawalShortValuesVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/ConsentStatusWithdrawalShortValuesVS"
      },
      "name" : "ConsentStatusWithdrawalShortValues",
      "description" : "consent states - minimal subset WITHDRAWAL documents",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-DesignationUseCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/DesignationUseCS"
      },
      "name" : "DesignationUse",
      "description" : "Use codes (contexts) for terminology designations",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-IdatElementsVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/IdatElementsVS"
      },
      "name" : "IdatElements",
      "description" : "Element names for use in $requestTasks operation.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-IdatElementsCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/IdatElementsCS"
      },
      "name" : "IdatElements",
      "description" : "Element names for use in $requestTasks operation.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-IdMatchingTypeVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/IdMatchingTypeVS"
      },
      "name" : "IdMatchingType",
      "description" : "ID matching types used in consent management",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-IdMatchingTypeCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/IdMatchingTypeCS"
      },
      "name" : "IdMatchingType",
      "description" : "ID matching types used in consent management",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-MatchStatusVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/MatchStatusVS"
      },
      "name" : "MatchStatus",
      "description" : "Possible match statuses in the context of adding patient identities.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-MatchStatusCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/MatchStatusCS"
      },
      "name" : "MatchStatus",
      "description" : "Possible match statuses in the context of adding patient identities.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-PolicyVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/PolicyVS"
      },
      "name" : "Policy",
      "description" : "common consent policies used in consent management in medical research",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-PolicyCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/PolicyCS"
      },
      "name" : "Policy",
      "description" : "Policies used in consent management",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-PolicyStatusVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/PolicyStatusVS"
      },
      "name" : "PolicyStatus",
      "description" : "set of policy status states used for consent management",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-SaveActionVS.html"
      }],
      "reference" : {
        "reference" : "ValueSet/SaveActionVS"
      },
      "name" : "SaveAction",
      "description" : "Possible save actions in the context of adding patient identities.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-SaveActionCS.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/SaveActionCS"
      },
      "name" : "SaveAction",
      "description" : "Possible save actions in the context of adding patient identities.",
      "exampleBoolean" : false
    }],
    "page" : {
      "nameUrl" : "toc.html",
      "title" : "Table of Contents",
      "generation" : "html",
      "page" : [{
        "nameUrl" : "index.html",
        "title" : "Implementation Guide Terminology",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "Allgemein.html",
        "title" : "Allgemein",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "Codesysteme.html",
        "title" : "Codesysteme",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "ValueSets.html",
        "title" : "Value Sets",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "SCC.html",
        "title" : "SCC",
        "generation" : "markdown"
      }]
    },
    "parameter" : [{
      "code" : "path-resource",
      "value" : "input/capabilities"
    },
    {
      "code" : "path-resource",
      "value" : "input/examples"
    },
    {
      "code" : "path-resource",
      "value" : "input/extensions"
    },
    {
      "code" : "path-resource",
      "value" : "input/models"
    },
    {
      "code" : "path-resource",
      "value" : "input/operations"
    },
    {
      "code" : "path-resource",
      "value" : "input/profiles"
    },
    {
      "code" : "path-resource",
      "value" : "input/resources"
    },
    {
      "code" : "path-resource",
      "value" : "input/vocabulary"
    },
    {
      "code" : "path-resource",
      "value" : "input/maps"
    },
    {
      "code" : "path-resource",
      "value" : "input/testing"
    },
    {
      "code" : "path-resource",
      "value" : "input/history"
    },
    {
      "code" : "path-resource",
      "value" : "fsh-generated/resources"
    },
    {
      "code" : "path-pages",
      "value" : "template/config"
    },
    {
      "code" : "path-pages",
      "value" : "input/images"
    },
    {
      "code" : "path-tx-cache",
      "value" : "input-cache/txcache"
    }]
  }
}

```
