# SCC - v2026.2.0

 ![](assets/images/Design-Logo-THS-deutsch-271-padding.png) 

 
 2026.2.0 - ci-build  

* [**Table of Contents**](toc.md)
* **SCC**

## SCC

### Semantic Consent Code (SCC)

Der Semantic Consent Code (SCC) besteht aus semantischen Achsen: CLASS, ACTION, PURPOSE, ACTOR.

SCC erlaubt Einwilligungsinhalte und -informationen unabhängig von Struktur oder Form semantisch zu beschreiben.

* schafft eine flexible und einheitliche Grundlage für die Verarbeitung von Einwilligungsdaten
* unterstützt die praktische Umsetzung des Willens der Patienten in Bezug auf Forschungsdaten
* Konvertierbarkeit bestehender Einwilligungskodierungen in SCC und zurück wurde erfolgreich evaluiert

Alle erforderlichen Informationen und [Einsatzszenarien](https://ars.els-cdn.com/content/image/1-s2.0-S1386505624002089-gr6.jpg) können der [Publikation](https://doi.org/10.1016/j.ijmedinf.2024.105545) entnommen werden

Inhaltlich verantwortlich: Dr. Martin Bialke, Dr. Monika Kraus.

 ![](assets/images/scc1.jpg) 

### Erforderliche CodeSysteme und ValueSets

| | | |
| :--- | :--- | :--- |
| CLASS | [ConsentPolicyClassCS](CodeSystem-ConsentPolicyClassCS.md) | [ConsentPolicyClassVS](ValueSet-ConsentPolicyClassVS.md) |
| ACTION | [ConsentPolicyActionCS](CodeSystem-ConsentPolicyActionCS.md) | [ConsentPolicyActionVS](ValueSet-ConsentPolicyActionVS.md) |
| PURPOSE | [ConsentPolicyPurposeCS](CodeSystem-ConsentPolicyPurposeCS.md) | [ConsentPolicyPurposeVS](ValueSet-ConsentPolicyPurposeVS.md) |
| ACTOR | [ConsentPolicyActorCS](CodeSystem-ConsentPolicyActorCS.md) | [ConsentPolicyActorVS](ValueSet-ConsentPolicyActorVS.md) |

### Prinzipien

* Atomare Codes des SCC sind eindeutig, d.h. gleiche Codes in unterschiedlichen Achsen sind nicht gestattet
* zur Beschreibung einer SCC Achse können 0-n Codes genutzt werden
* beim Konvertieren von Policies in SCC können Policy-Namensbestandteile ohne Pendant im offiziellen Valueset des SCC entsprechend der Achse auf "undefined" gemapped werden, z.B. für einen unbekannten Purpose `purpose_undefined`

### FHIR basierte Nutzungsszenarien

FHIR-SEARCH basierte Abfragbarkeit über Consent.provision

Beispiel: **finde alle Consent-Ressourcen, die die EU-DSGVO-konforme Bereitstellung von medizinischen Daten gestatten (egal ob MII Broad Consent, Nukleus, DZHK, …) bei der folgender SCC Code gesetzt ist: MDAT+provide+EU_GDPR_LEVEL**

```
GET [base]/Consent?provisionType=permit
& provisionClass=https://ths-greifswald.de/fhir/CodeSystem/gics/ConsentPolicyClass|MDAT
& provisionAction=https://ths-greifswald.de/fhir/CodeSystem/gics/ConsentPolicyAction|provide
& provisionPurpose=https://ths-greifswald.de/fhir/CodeSystem/gics/ConsentPolicyPurpose|EU_GDPR_LEVEL

```

### Technische Umsetzung

* Erste Konzepte existieren und sind [publiziert](https://doi.org/10.1186/s12967-026-08437-y)
* Prototyp zur Konvertierung/Interpretation von Consent Policy nach SCC sowie von SCC nach Consent Policy [existiert](https://doi.org/10.1016/j.ijmedinf.2024.105545)
* **Technische Implementierung steht mit Stand Dez 2026 noch aus.**

