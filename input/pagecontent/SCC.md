### Semantic Consent Code (SCC)

Der Semantic Consent Code (SCC) besteht aus semantischen Achsen: CLASS, ACTION, PURPOSE, ACTOR. 

SCC erlaubt Einwilligungsinhalte und -informationen unabhängig von Struktur oder Form semantisch zu beschreiben.

- schafft eine flexible und einheitliche Grundlage für die Verarbeitung von Einwilligungsdaten
- unterstützt die praktische Umsetzung des Willens der Patienten in Bezug auf Forschungsdaten
- Konvertierbarkeit bestehender Einwilligungskodierungen in SCC und zurück wurde erfolgreich evaluiert

Alle erforderlichen Informationen und [Einsatzszenarien](https://ars.els-cdn.com/content/image/1-s2.0-S1386505624002089-gr6.jpg) können der [Publikation](https://doi.org/10.1016/j.ijmedinf.2024.105545) entnommen werden

Inhaltlich verantwortlich: Dr. Martin Bialke, Dr. Monika Kraus.


<p>
  <img width="500" style="float: none;" src="assets/images/scc1.jpg">
</p>

### Erforderliche CodeSysteme und ValueSets

| Achse   | Codesystem                                                      | Valueset                                                    |
|---------|-----------------------------------------------------------------|-------------------------------------------------------------|
| CLASS   | [ConsentPolicyClassCS](CodeSystem-ConsentPolicyClassCS.html)    | [ConsentPolicyClassVS](ValueSet-ConsentPolicyClassVS.html)  |
| ACTION  | [ConsentPolicyActionCS](CodeSystem-ConsentPolicyActionCS.html)  | [ConsentPolicyActionVS](ValueSet-ConsentPolicyActionVS.html) |
| PURPOSE | [ConsentPolicyPurposeCS](CodeSystem-ConsentPolicyPurposeCS.html) | [ConsentPolicyPurposeVS](ValueSet-ConsentPolicyPurposeVS.html) |
| ACTOR   | [ConsentPolicyActorCS](CodeSystem-ConsentPolicyActorCS.html)    | [ConsentPolicyActorVS](ValueSet-ConsentPolicyActorVS.html)  |

### Prinzipien
- Atomare Codes des SCC sind eindeutig, d.h. gleiche Codes in unterschiedlichen Achsen sind nicht gestattet
- zur Beschreibung einer SCC Achse können 0-n Codes genutzt werden
- beim Konvertieren von Policies in SCC können Policy-Namensbestandteile ohne Pendant im offiziellen Valueset des SCC entsprechend der Achse auf "undefined" gemapped werden, z.B. für einen unbekannten Purpose  `purpose_undefined` 

### FHIR basierte Nutzungsszenarien

FHIR-SEARCH basierte Abfragbarkeit über Consent.provision

Beispiel: *finde alle Consent-Ressourcen, die die EU-DSGVO-konforme Bereitstellung von medizinischen Daten gestatten 
(egal ob MII Broad Consent, Nukleus, DZHK, ...) bei der folgender SCC Code gesetzt ist: MDAT+provide+EU_GDPR_LEVEL*

```
GET [base]/Consent?provisionType=permit
& provisionClass=https://ths-greifswald.de/fhir/CodeSystem/gics/ConsentPolicyClass|MDAT
& provisionAction=https://ths-greifswald.de/fhir/CodeSystem/gics/ConsentPolicyAction|provide
& provisionPurpose=https://ths-greifswald.de/fhir/CodeSystem/gics/ConsentPolicyPurpose|EU_GDPR_LEVEL
```
### Technische Umsetzung

- Erste Konzepte existieren und sind [publiziert](https://doi.org/10.1186/s12967-026-08437-y) 
- Prototyp zur Konvertierung/Interpretation von Consent Policy nach SCC sowie von SCC nach Consent Policy [existiert](https://doi.org/10.1016/j.ijmedinf.2024.105545)
- **Technische Implementierung steht mit Stand Dez 2026 noch aus.**