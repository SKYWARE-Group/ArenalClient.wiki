## Preface

In endpoints which return list of objects, there is a filtering expression, represented as query string. Here is the example:
```
GET https://base-arenal-url.com/api/orders?where=(providerId,eq,'G-123456')
```

## Implementation

### Where expression

### Predicate

<img src="https://user-images.githubusercontent.com/10154711/228406969-9c60d2ea-cef7-43f9-a0e2-2c3ee0e193a3.png" width="70%"/>

Examples
```
(providerId,eq,'G-123456')
(created,gt,2023-03-01)
```