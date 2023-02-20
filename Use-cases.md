# Use cases

## Laboratory order

The laboratory or medical center makes an order to a central laboratory. In this case, the samples are collected in the medical center or smaller lab and are sent to central laboratory for testing.

In the example below, the order consists of a two tests (Glucose and Albumin) and one sample (Serum). Both parties agrees that tests and sample types are coded with LOINC codes. Тhe patient is identified with Bulgarian EGN (ЕГН).

```json
{
  "created": "2023-02-20T07:08:13.9855271+02:00",
  "version": 0,
  "status": "free",
  "patient": {
    "identifiers": [
      {
        "authority": "bg.grao",
        "value": "8005071254"
      }
    ],
    "givenName": "Ivan",
    "middleName": "Petrov",
    "familyName": "Vasilev",
    "dateOfBirth": "1980-05-07T00:00:00",
    "isDateOfBirthApproximate": false,
    "isMale": true,
    "contacts": [
      {
        "type": "phone",
        "value": "0878133001"
      }
    ]
  },
  "sevrices": [
    {
      "id": {
        "authority": "org.loinc",
        "value": "14749-6"
      },
      "name": "Glucose"
    },
    {
      "id": {
        "authority": "org.loinc",
        "value": "54347-0"
      },
      "name": "Albumin"
    }
  ],
  "samples": [
    {
      "typeId": {
        "authority": "org.loinc",
        "dictionary": "0487",
        "value": "SER"
      },
      "id": {
        "authority": "local",
        "value": "S02F25"
      },
      "taken": "2023-02-20T05:08:14.0066431+02:00"
    }
  ],
  "arenalId": "n1-0-as6g"
}
```