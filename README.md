## Draft FAIR+S Reporting Checklist for the Paper “Toward a Framework for Performance and Carbon Footprint Assessment of Payment Channel Network Solutions”

### Citation

```python
Valko, D., & Marx Gómez, J. (2026). Toward a framework for performance and carbon footprint assessment of payment channel network solutions. In Proc. of the EnviroInfo 2026 Conference. https://doi.org/10.18420/env2026_12
```

```python
@inproceedings{ValkoMarxGomez2026,
  title     = {Toward a framework for performance and carbon footprint assessment of payment channel network solutions},
  author    = {Danila Valko and Jorge {Marx G\'omez}},
  editor    = {Wohlgemuth, Volker and Naumann, Stefan and Behrens, Grit and Burchard-Dziubinska, Malgorzata},
  year      = {2026},
  booktitle = {Proc. of the EnviroInfo 2026 Conference},
  publisher = {Gesellschaft für Informatik e.V.},
  pages     = {139--148},
  address   = {Bonn},
  doi       = {10.18420/env2026_12}
}
```


### FAIR+S reporting checklist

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
