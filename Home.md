# Preface

Arenal is a secure and consistent Health Information Management System, which is intended to mediate a lot of processes between parties in healtcare process (see Use Cases).

This project consist of two parts - data model and client.

## Data model

The data model is a specification for structured data in messages between involved parties. We do our best to comply with existing standards such as [HL7](https://www.hl7.org/), [FHIR](https://www.hl7.org/fhir/overview.html), [IHE](https://www.ihe.net/), [Loinc](https://loinc.org/), [SNOMED-CT](https://www.snomed.org/), [DICOM](https://www.dicomstandard.org/), etc.

## Client

The Arenal Client built on top of the `System.Net.Http` stack. If you're familiar with `HttpClient`, you probably already know this [advice](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient#remarks)

> HttpClient is intended to be instantiated once and re-used throughout the life of an application. Especially in server applications, creating a new HttpClient instance for every request will exhaust the number of sockets available under heavy loads. This will result in SocketException errors.

The Arenal Client is implemented as extension methods.

## Contents:
* [[Authentication and Authorization|Authentication]]
* [[Data Model|Data Model]]
* [[Identifiers|Identifiers]]
* Use cases
  * [[Inter-Laboratory Workflow|Inter-Laboratory Workflow]]

