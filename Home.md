# Preface

The Arenal Client built on top of the `System.Net.Http` stack. If you're familiar with `HttpClient`, you probably already know this [advice](https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient#remarks)

> HttpClient is intended to be instantiated once and re-used throughout the life of an application. Especially in server applications, creating a new HttpClient instance for every request will exhaust the number of sockets available under heavy loads. This will result in SocketException errors.

The Arenal Client is implemented as extension methods.

## Contents:
* [[Authentication and Authorization|Authentication]]
* [[Data Model|Data Model]]
* [[Identifiers|Identifiers]]
* Use cases
  * [[Inter-Laboratory Workflow|Inter-Laboratory Workflow]]

