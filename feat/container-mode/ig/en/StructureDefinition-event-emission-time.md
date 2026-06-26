# Emission Time - Notification d'Événements v3.0.0

## Extension: Emission Time 

Cette information identifie la date l’heure de l’émission d’un évènement.

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [NdE_NotificationRequestNdE](StructureDefinition-nde-notificationrequest.md)
* Examples for this Extension: [CommunicationRequest/com1](CommunicationRequest-com1.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/ans.fhir.fr.nde|current/StructureDefinition/StructureDefinition-event-emission-time.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-event-emission-time.csv), [Excel](../StructureDefinition-event-emission-time.xlsx), [Schematron](../StructureDefinition-event-emission-time.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "event-emission-time",
  "url" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/event-emission-time",
  "version" : "3.0.0",
  "name" : "NdE_EventEmissionTime",
  "title" : "Emission Time",
  "status" : "active",
  "date" : "2026-06-26T10:32:50+00:00",
  "publisher" : "Agence du Numérique en Santé (ANS) - 2-10 Rue d'Oradour-sur-Glane, 75015 Paris",
  "contact" : [{
    "name" : "Agence du Numérique en Santé (ANS) - 2-10 Rue d'Oradour-sur-Glane, 75015 Paris",
    "telecom" : [{
      "system" : "url",
      "value" : "https://esante.gouv.fr"
    }]
  }],
  "description" : "Cette information identifie la date l’heure de l’émission d’un évènement.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "FR",
      "display" : "FRANCE"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  }],
  "kind" : "complex-type",
  "abstract" : false,
  "context" : [{
    "type" : "element",
    "expression" : "CommunicationRequest"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Emission Time",
      "definition" : "Cette information identifie la date l’heure de l’émission d’un évènement."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/event-emission-time"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "dateTime"
      }]
    }]
  }
}

```
