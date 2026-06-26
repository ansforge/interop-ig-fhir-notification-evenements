# com1 - Notification d'Événements v3.0.0

## Example CommunicationRequest: com1



## Resource Content

```json
{
  "resourceType" : "CommunicationRequest",
  "id" : "com1",
  "meta" : {
    "profile" : ["https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/nde-notificationrequest"]
  },
  "contained" : [{
    "resourceType" : "Organization",
    "id" : "org1",
    "meta" : {
      "profile" : ["https://hl7.fr/ig/fhir/core/StructureDefinition/fr-core-organization"]
    },
    "name" : "Service de pneumologie, Hôpital Test",
    "telecom" : [{
      "system" : "phone",
      "value" : "022-655 6780"
    },
    {
      "system" : "email",
      "value" : "pneumo@hopitalTest.fr",
      "use" : "work"
    }],
    "address" : [{
      "line" : ["Aile ouest, étage 5"]
    }]
  },
  {
    "resourceType" : "Patient",
    "id" : "pat1",
    "meta" : {
      "profile" : ["https://hl7.fr/ig/fhir/core/StructureDefinition/fr-core-patient"]
    },
    "extension" : [{
      "extension" : [{
        "url" : "identityStatus",
        "valueCoding" : {
          "system" : "https://hl7.fr/ig/fhir/core/CodeSystem/fr-core-cs-v2-0445",
          "code" : "VALI",
          "display" : "Identité validée"
        }
      },
      {
        "url" : "validationDate",
        "valueDate" : "2020-04-22"
      },
      {
        "url" : "validationMode",
        "valueCoding" : {
          "code" : "CN",
          "display" : "Carte nationale d'identité"
        }
      }],
      "url" : "https://hl7.fr/ig/fhir/core/StructureDefinition/fr-core-identity-reliability"
    }],
    "name" : [{
      "use" : "usual",
      "family" : "Robert",
      "given" : ["Langdon"],
      "prefix" : ["MR"]
    }],
    "telecom" : [{
      "system" : "phone",
      "value" : "(03) 3410 5613",
      "use" : "mobile",
      "rank" : 1
    }],
    "gender" : "male",
    "birthDate" : "1960-03-20"
  },
  {
    "resourceType" : "Practitioner",
    "id" : "pract1",
    "meta" : {
      "profile" : ["https://hl7.fr/ig/fhir/core/StructureDefinition/fr-core-practitioner"]
    },
    "identifier" : [{
      "system" : "https://rpps.esante.gouv.fr",
      "value" : "801234567897"
    }],
    "name" : [{
      "use" : "official",
      "family" : "Durand (Pneumologue)",
      "given" : ["Pierre"],
      "suffix" : ["DR"]
    }]
  }],
  "extension" : [{
    "url" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/event-type",
    "valueCodeableConcept" : {
      "coding" : [{
        "system" : "https://mos.esante.gouv.fr/NOS/TRE_R254-TypeEvenement/FHIR/TRE-R254-TypeEvenement",
        "code" : "SOR",
        "display" : "Sortie d'un patient de l'établissement de santé"
      }]
    }
  },
  {
    "url" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/event-time",
    "valueDateTime" : "2019-01-01T00:00:00Z"
  },
  {
    "url" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/event-emission-time",
    "valueDateTime" : "2019-01-01T02:00:00Z"
  }],
  "basedOn" : [{
    "reference" : "http://serverexample.org/FHIR/Subscription/sub1"
  }],
  "status" : "active",
  "medium" : [{
    "coding" : [{
      "system" : "https://mos.esante.gouv.fr/NOS/TRE_R200-CanalCommunication/FHIR/TRE-R200-CanalCommunication",
      "code" : "3",
      "display" : "Courrier électronique"
    }]
  }],
  "subject" : {
    "reference" : "#pat1"
  },
  "payload" : [{
    "contentString" : "Notifications de sortie du patient Robert Langdon"
  }],
  "requester" : {
    "reference" : "#org1"
  },
  "recipient" : [{
    "extension" : [{
      "url" : "https://interop.esante.gouv.fr/ig/fhir/nde/StructureDefinition/recipient-endpoint",
      "valueUrl" : "mailto:mailto:pierre.durant@aphp.fr"
    }],
    "reference" : "#pract1"
  }]
}

```
