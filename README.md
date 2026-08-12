### FAIR+S reporting checklist (draft)

| Layer           | Required reporting | Example              |
| --------------- | ------------------ | -------------------- |
| Performance     | Runtime            | seconds/payment      |
| Performance     | Payment success    | %                    |
| Performance     | Routing hops       | hops/payment         |
| Resource        | CPU model          | Intel Xeon X         |
| Resource        | CPU utilization    | %                    |
| Resource        | Memory             | GB                   |
| Resource        | Network traffic    | MB/payment           |
| Resource        | Power              | W                    |
| Sustainability  | Energy             | Wh/payment           |
| Sustainability  | Carbon intensity   | gCO₂e/kWh            |
| Sustainability  | Operational carbon | gCO₂e/payment        |
| Sustainability  | Embodied carbon    | gCO₂e/payment        |
| Reproducibility | Code               | repository/commit    |
| Reproducibility | Environment        | OS/software versions |
| Reproducibility | Measurement tool   | CodeCarbon version   |
| Context         | Location           | country/region       |
| Context         | Electricity data   | source/year          |


### Benchmark FAIR+S against existing frameworks and Green Software Foundation guidance

| Requirement                       | FAIR | FAIR4RS | FAIR+S |               SCI |     GSF principles |
| --------------------------------- | ---: | ------: | -----: | ----------------: | -----------------: |
| Findability                       |    ✓ |       ✓ |      ✓ |                 – |                  – |
| Accessibility                     |    ✓ |       ✓ |      ✓ |                 – |                  – |
| Interoperability                  |    ✓ |       ✓ |      ✓ |                 – |                  – |
| Reusability                       |    ✓ |       ✓ |      ✓ |                 – |                  – |
| Energy measurement                |    – |       – |      ✓ |                 ✓ |                  ✓ |
| Carbon intensity                  |    – |       – |      ✓ |                 ✓ |                  ✓ |
| Functional unit                   |    – |       – |      ✓ |                 ✓ |                  ✓ |
| Embodied carbon                   |    – |       – |      ✓ |                 ✓ | depending on scope |
| Geographic context                |    – |       – |      ✓ |                 ✓ |                  ✓ |
| Uncertainty                       |    – |       – |      ✓ |                 ✓ |                  ✓ |
| Research-artifact reproducibility |    ✓ |       ✓ |      ✓ | not primary focus |            partial |
