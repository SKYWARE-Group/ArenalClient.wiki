# Inter-Laboratory Workflow

The laboratory or medical center makes an order to a central laboratory. In this case, the samples are collected in the medical center or smaller lab and are sent to central laboratory for testing. The central laboratory provide endpoints for result retreival.

This use case is a kind of implementation of [IHE Inter Laboratory Workflow - ILW](https://wiki.ihe.net/index.php/Inter_Laboratory_Workflow). Currently only Web API is implemented. Further versions will have [HL7](https://www.hl7.org/) bindings and will strictly comply wit ILW.

```mermaid
sequenceDiagram
    actor ORD as Ordering Lab
    participant  A as Arenal
    actor PRV as Provider Lab
    loop When needed
        ORD->>+A: Place/Update order
        A-->-ORD: Accept order
        A->>PRV: Push event
    end
    Note over A: Order: Available
    PRV->>+A: Get orders
    A-->-PRV: Orders list
    loop When arrived
        PRV->>+A: Take/Release order
        A-->-PRV: Order
        A->>ORD: Push event
    end
    Note over A: Order: Taken
    ORD->>+A: Check status
    A-->-ORD: Token
    ORD->>+PRV: Get results
    PRV-->-ORD: Results
```