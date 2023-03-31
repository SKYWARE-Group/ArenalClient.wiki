## Preface

AQL (Arenal Query Language) is a SQL-like language for defining filters. In the endpoints which return list of objects, there is a AQL expression, represented as query string. Here is the example:
```
GET https://base-arenal-url.com/api/orders?where=(providerId,eq,'G-123456')
```

## Implementation

AQL is used only for definition of a WHERE clause. Property names are **case-insensitive**.

### Predicate

<img src="https://user-images.githubusercontent.com/10154711/228428609-0774b2d4-9ab9-42d0-b30a-5a402f76efb8.png" width="60%"/>

<img src="https://user-images.githubusercontent.com/10154711/228595633-f27f2cea-8b7a-48ff-8717-3e9e3cad4287.png" width="70%"/>


Examples
```
(providerId,eq,'G-123456')
(created,gt,2023-03-01)
(created,bw,2023-03-01,2023-03-34)
```