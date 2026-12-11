# Crossflow Tube Heat Transfer

A conjugate heat-transfer study of a single crossflow tube in ANSYS Fluent for Heat Transfer I. Water at 80 °C and 0.5 m/s flows inside a 100 mm copper tube with a 1 mm wall, and air at 20 °C flows across it. I compared circular, square and hexagonal cross sections with a characteristic dimension of 20 mm, each at external Reynolds numbers of 10,000, 30,000 and 50,000, and solved water, copper and air together as one three-dimensional problem with the k-ω SST turbulence model.

For the report I rechecked the Fluent results against correlations, energy balances and a momentum balance. The circular tube passes every check. The square and hexagonal results do not, so the ranking of the three shapes is unconfirmed.

![Computational domain: air inlet on the left, pressure outlet, the tube with its water inlet and outlet](docs/images/computational-domain.png)

*The computational domain from the assignment.*

## Model and mesh

A five-mesh study on the circular tube at Re = 10,000 kept the heat rate within 1.3%. I used its 4 mm mesh with 265,236 elements for every case, although the pressure drop still fell by 23% on the finest mesh.

![Heat rate and air pressure drop against the number of elements for the circular tube](docs/images/mesh-study.png)

The checks compare the inner (water-side) Nusselt number with the Dittus-Boelter correlation for a cooled fluid and the outer (air-side) Nusselt number with the Hilpert correlation for crossflow over a cylinder:

$$Nu_{in} = 0.023 Re^{0.8} Pr^{0.3}, \qquad Nu_{out} = C Re^{m} Pr^{1/3}$$

where $C$ and $m$ depend on the Reynolds number range.

## Results

| Cross section | Re | Heat rate (W) | Air pressure drop (Pa) | Mean outer wall temperature (K) |
|:--|--:|--:|--:|--:|
| Circular | 10,000 | 37.68 | 6.28 | 351.18 |
| Circular | 30,000 | 65.48 | 57.02 | 349.90 |
| Circular | 50,000 | 88.94 | 172.31 | 348.75 |
| Square | 10,000 | 20.31 | 6.37 | 367.86 |
| Square | 30,000 | 40.50 | 53.25 | 375.04 |
| Square | 50,000 | 63.55 | 154.12 | 382.10 |
| Hexagonal | 10,000 | 8.70 | 3.08 | 352.19 |
| Hexagonal | 30,000 | 16.06 | 27.43 | 351.38 |
| Hexagonal | 50,000 | 21.73 | 77.06 | 350.75 |

In Fluent the circular tube transferred the most heat and the hexagonal tube had the lowest pressure drop.

![Heat rate and air pressure drop of the three cross sections against Reynolds number](docs/images/heat-rate-and-pressure-drop.png)

## What the checks show

- **Circular tube.** The inner Nusselt number agrees with Dittus-Boelter within 5.3%, so its heat rate and wall temperature are consistent with the water side. Its outer Nusselt number lies 28 to 46% above the Hilpert correlation, and its pressure drop fits the drag of a circular cylinder.
- **Square tube.** The mean wall temperature exceeds the 80 °C (353.15 K) water inlet temperature, which no steady solution can produce, and the pressure drop is too low for the drag of a square section.
- **Hexagonal tube.** The heat rate is less than half of what its wall temperature implies, and the runs stopped before 100 iterations.

![Velocity magnitude on the midplane of the square tube at Re = 10,000](docs/images/square-tube-velocity-re10000.png)

*Velocity magnitude around the square tube at Re = 10,000.*

## Files

| Path | Contents |
|:--|:--|
| `original/fluent-project-report.pdf` | The report I submitted for the course, with the Fluent setup, contours and tables |
| `docs/` | The rewritten project report (PDF and Word), with the checks above, and the figures used here |

The Fluent case and data files were not kept, so the simulations cannot be reopened from this repository; the settings needed to rebuild them are in both reports. The course brief is not included.

## Report

[docs/Crossflow Tube Heat Transfer - Project Report.pdf](docs/Crossflow%20Tube%20Heat%20Transfer%20-%20Project%20Report.pdf) ([Word version](docs/Crossflow%20Tube%20Heat%20Transfer%20-%20Project%20Report.docx)) covers the geometry and boundary conditions, the mesh study, the nine cases, the correlations, the consistency checks and the limitations.

Course project for Heat Transfer I (instructor: Dr. Mohamad Ali Bijarchi), Sharif University of Technology, June to July 2026.

## License

The text and figures are released under the MIT License. See [LICENSE](LICENSE).

---

Reza Barzegar, B.Sc. student in Mechanical Engineering, Sharif University of Technology · [github.com/iamrezabarzegar](https://github.com/iamrezabarzegar)
