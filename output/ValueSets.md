# Value Sets - v2026.2.0

 ![](assets/images/Design-Logo-THS-deutsch-271-padding.png) 

 
 2026.2.0 - ci-build  

* [**Table of Contents**](toc.md)
* **Value Sets**

## Value Sets

Die ValueSets sind in eines oder mehrere der Profile integriert, soweit sie jeweils relevant sind.

In der nachfolgenden Tabelle werden die im Rahmen dieses Leitfadens definierten ValueSets erläutert. Ggf. weitere verwendete ValueSets (z.B. FHIR Core-ValueSets) sind [im FHIR-Standard](http://www.hl7.org/fhir/r4) bzw. im jeweiligen Quell-Leitfaden dokumentiert.

| | |
| :--- | :--- |
| [ BloomfilterType ](ValueSet-BloomfilterTypeVS.md) | Types of Bloomfilters. (DRAFT) |
| [ ConsentComponentType ](ValueSet-ConsentComponentTypeVS.md) | Types of consent components relevant to gICS for differentiation as a search criterion |
| [ ConsentPolicyAction ](ValueSet-ConsentPolicyActionVS.md) | Extensible description of the permissible (data processing-) action resulting from consented module or policy. |
| [ ConsentPolicyActor ](ValueSet-ConsentPolicyActorVS.md) | Expandable categorisation of consumer/requestor of a consent enforcement request related to a specific consent component (e.g. policy or module) |
| [ ConsentPolicyClass ](ValueSet-ConsentPolicyClassVS.md) | Extensible description of the application perspective of a ConsentPolicy (e.g. selected data view 'IDAT') |
| [ ConsentPolicyPurpose ](ValueSet-ConsentPolicyPurposeVS.md) | Expandable specification of the application context and/or scope of a consent policy or module |
| [ ConsentStatusConsentFullValues ](ValueSet-ConsentStatusConsentFullValuesVS.md) | consent states - subset CONSENT documents |
| [ ConsentStatusConsentOptOutFullValues ](ValueSet-ConsentStatusConsentOptOutFullValuesVS.md) | consent states - subset OPT-OUT-CONSENT documents |
| [ ConsentStatusConsentOptOutShortValues ](ValueSet-ConsentStatusConsentOptOutShortValuesVS.md) | consent states - minimal subset OPT-OUT-CONSENT documents |
| [ ConsentStatusConsentShortValues ](ValueSet-ConsentStatusConsentShortValuesVS.md) | consent states - minimal subset CONSENT documents |
| [ ConsentStatusObjectionFullValues ](ValueSet-ConsentStatusObjectionFullValuesVS.md) | consent states - subset OBJECTION documents |
| [ ConsentStatusObjectionShortValues ](ValueSet-ConsentStatusObjectionShortValuesVS.md) | consent states - minimal subset OBJECTION documents |
| [ ConsentStatusRefusalFullValues ](ValueSet-ConsentStatusRefusalFullValuesVS.md) | consent states - subset REFUSAL documents |
| [ ConsentStatusRefusalShortValues ](ValueSet-ConsentStatusRefusalShortValuesVS.md) | consent states - minimal subset REFUSAL documents |
| [ ConsentStatus ](ValueSet-ConsentStatusVS.md) | consent states are used to depict the participant’s will. Therefore, documentation should allow different status values. Further details from https://doi.org/10.1186/s12967-020-02457-y |
| [ ConsentStatusWithdrawalFullValues ](ValueSet-ConsentStatusWithdrawalFullValuesVS.md) | consent states - subset WITHDRAWAL documents |
| [ ConsentStatusWithdrawalShortValues ](ValueSet-ConsentStatusWithdrawalShortValuesVS.md) | consent states - minimal subset WITHDRAWAL documents |
| [ IdMatchingType ](ValueSet-IdMatchingTypeVS.md) | ID matching types used in consent management |
| [ IdatElements ](ValueSet-IdatElementsVS.md) | Element names for use in $requestTasks operation. |
| [ MatchStatus ](ValueSet-MatchStatusVS.md) | Possible match statuses in the context of adding patient identities. |
| [ PolicyStatus ](ValueSet-PolicyStatusVS.md) | set of policy status states used for consent management |
| [ Policy ](ValueSet-PolicyVS.md) | common consent policies used in consent management in medical research |
| [ SaveAction ](ValueSet-SaveActionVS.md) | Possible save actions in the context of adding patient identities. |

