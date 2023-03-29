## Preface

In the endpoints which return list of objects, there is a filtering expression, represented as query string. Here is the example:
```
GET https://base-arenal-url.com/api/orders?where=(providerId,eq,'G-123456')
```

## Implementation

### Where expression

### Predicate

<img src="https://user-images.githubusercontent.com/10154711/228409155-a3c12c76-c869-4dc4-a892-e434629277f7.png" width="70%"/>

Examples
```
(providerId,eq,'G-123456')
(created,gt,2023-03-01)
```