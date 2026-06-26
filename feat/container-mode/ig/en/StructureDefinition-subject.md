# Subject - Notification d'Événements v3.0.0

## Extension: Subject 

Référence au profil français de la ressource Patient contenant les informations relatives à la personne prise en charge (ou au patient).

**Context of Use**

**Usage info**

**Usages:**

* Use this Extension: [NdE_SubscriptionNdE](StructureDefinition-nde-subscription.md)
* Examples for this Extension: [Subscription/sub1](Subscription-sub1.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/ans.fhir.fr.nde|current/StructureDefinition/StructureDefinition-subject.json)

### Formal Views of Extension Content

 [Description Differentials, Snapshots, and other representations](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](../StructureDefinition-subject.csv), [Excel](../StructureDefinition-subject.xlsx), [Schematron](../StructureDefinition-subject.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "subject",
  "url" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/subject",
  "version" : "3.0.0",
  "name" : "NdE_Subject",
  "title" : "Subject",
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
  "description" : "Référence au profil français de la ressource Patient contenant les informations relatives à la personne prise en charge (ou au patient).",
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
    "expression" : "Subscription"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Subject",
      "definition" : "Référence au profil français de la ressource Patient contenant les informations relatives à la personne prise en charge (ou au patient)."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/subject"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://hl7.fr/ig/fhir/core/StructureDefinition/fr-core-patient",
        "https://hl7.fr/ig/fhir/core/StructureDefinition/fr-core-patient-ins"]
      }]
    }]
  }
}

```
