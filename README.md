# Simulation Methods in Engineering — SCC Power Consumption

Project data for the **Simulation Methods in Engineering** course (SoSe-2024, Group B 3), titled *Power Demands and Possible Photovoltaic Supply for the Service Center for Computer Systems and Communication (SCC)* at Bauhaus-Universität Weimar.

The AnyLogic model combines the SCC's continuous server electricity demand with rooftop photovoltaic generation, wind generation, grid supply, and a battery storage unit, and evaluates nightly server-capacity reduction scenarios.

## Team

- Kuntal Pawan Dive
- Abhishek Dilip Patil
- Gopal Dagaji Patil
- Swaraj Sudhakar Sonawane
- Sai Bhargav Thoomu

## Contents

```
Simulation Methods in Engineering/
├── README.md                         This file
├── LICENSE                           CC BY 4.0 License (all original project material)
├── COPYRIGHT.md                      Copyright holders, attribution, and third-party notices
├── CITATION.cff                      Citation metadata for the report and model
└── SCC power consumption/
    ├── SCC_power_consumption.alp     AnyLogic model
    ├── scc_power_consumption_Documentation.html
    │                                 Generated model documentation (local paths)
    ├── Simulation.mp4                Model run video
    ├── Simulation.jpg                Video poster image
    ├── formulas.docx                 Calculation notes
    ├── radiation_data.xlsx           Solar/wind input data and monthly table
    ├── attributes.txt                Icon attribution (Flaticon)
    ├── report/
    │   └── Siumation_Report.pdf      Project report
    ├── NREL data/
    │   └── NREL_data.xlsx            NSRDB 2022 hourly weather data (8,760 rows)
    ├── database/
    │   ├── db.data                   AnyLogic HSQLDB database file
    │   ├── db.properties             HSQLDB properties
    │   └── db.script                 HSQLDB schema/script
    ├── 3d/
    │   ├── building_3.dae            Building 3D geometry
    │   └── solar_panel.dae           Solar panel 3D geometry
    ├── Anylogic snips/               Screenshots of individual model agents and flowcharts
    └── *.jpg                         Model icons and component images
```

## Model inputs and parameters

| Component | Value |
| --- | --- |
| Weather data | NSRDB (NREL) 2022, 8,760 hourly records, 50.97° N / 11.34° E |
| PV array | 78 × 445 W modules (34.71 kW), 37° tilt, 180° azimuth, 24.1% efficiency |
| Wind turbines | 2 × 5 kW, air density 1.225 kg/m³, swept area π × 1.6² m², 30% efficiency, 2 m/s cut-in |
| Inverter | 96% efficiency |
| Battery storage | LG Chem RESU 10H 400 V (9.8 kWh, 5 kW); `RESU10`, `batteryCapacity = 9800*10`, `batteryRate = 5000*10`, grid source rate set to 0 at 80% charge and restored at 20% |
| SCC demand | 197,235 kWh/year, 22.5 kW base load |
| Nightly reduction (report) | 10% / 15% / 20% server-capacity reduction, 22:00–06:00 |
| Nightly reduction (model) | `powerReduction = 0.1`, active for `hour > 20 \|\| hour < 5` (21:00–05:00) |

The simulated annual renewable output is 37.121 MWh, compared with a 34.710 MWh reference PV yield. The nightly reduction scenarios save 6,570 / 9,855 / 13,140 kWh per year for 10% / 15% / 20% reduction, respectively (report figures). Note that the report and the exported model use slightly different nightly reduction windows.

## Opening the model

1. Open `SCC power consumption/SCC_power_consumption.alp` in AnyLogic.
2. Keep the `SCC power consumption/` folder structure intact: the model references the 3D assets, input spreadsheets, and HSQLDB `database/` folder by relative path.
3. `scc_power_consumption_Documentation.html` can be opened in a browser as a readable overview of the model's agents, parameters, and equations, but it contains absolute local paths from the original machine and is not portable as-is.

## Sources and attribution

- Solar irradiation and weather data: National Solar Radiation Database (NSRDB), National Renewable Energy Laboratory (NREL).
- Model icons: Flaticon (see `attributes.txt`).
- Method background and results: `report/Siumation_Report.pdf`.

## Copyright and license

Copyright (c) 2024 Kuntal Pawan Dive, Abhishek Dilip Patil, Gopal Dagaji Patil, Swaraj Sudhakar Sonawane, Sai Bhargav Thoomu.

The original project materials — the report, written project description and concept, AnyLogic model and its documentation, diagrams, calculations, 3D assets, and simulation video — are open source under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE). Reuse is permitted with attribution.

See [COPYRIGHT.md](COPYRIGHT.md) for the full copyright notice, attribution/citation guidance, and third-party exclusions (NSRDB/NREL data, Flaticon icons, and AnyLogic software).
