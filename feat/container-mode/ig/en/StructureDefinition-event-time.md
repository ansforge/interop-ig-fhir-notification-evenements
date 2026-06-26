# Event Time - Notification d'Événements v3.0.0

## Extension: Event Time 

Date à laquelle l’évènement a eu lieu.

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [NdE_EventDeclarationNdE](StructureDefinition-nde-eventdeclaration.md) and [NdE_NotificationRequestNdE](StructureDefinition-nde-notificationrequest.md)
* Examples for this Extension: [CommunicationRequest/com1](CommunicationRequest-com1.md) and [CommunicationRequest/com2](CommunicationRequest-com2.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/ans.fhir.fr.nde|current/StructureDefinition/StructureDefinition-event-time.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-event-time.csv), [Excel](../StructureDefinition-event-time.xlsx), [Schematron](../StructureDefinition-event-time.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "event-time",
  "url" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/event-time",
  "version" : "3.0.0",
  "name" : "NdE_EventTime",
  "title" : "Event Time",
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
  "description" : "Date à laquelle l’évènement a eu lieu.",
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
      "short" : "Event Time",
      "definition" : "Date à laquelle l’évènement a eu lieu."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/event-time"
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
