# Use cases

## Laboratory order

The laboratory or medical center makes an order to a central laboratory. In this case, the samples are collected in the medical center or smaller lab and are sent to central laboratory for testing.

In the example below, the order consists of a two tests (Glucose and Albumin) and one sample (Serum). Both parties agrees that tests and sample types are coded with LOINC codes. Тhe patient is identified with Bulgarian EGN (ЕГН).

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