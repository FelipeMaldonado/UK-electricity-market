# UK Day-Ahead Electricity Market Analysis with PyPSA

A Jupyter notebook replicating the approach of [Pypsa-Day-Ahead-Market-Notes](https://github.com/Laveet/Pypsa-Day-Ahead-Market-Notes) for the **Great Britain (GB) electricity market**. It pulls live data from open APIs, builds a simplified 7-node GB transmission network, and runs zonal vs nodal optimal power flow (OPF) simulations to show the real cost of transmission congestion.

---

## What the notebook does

| Section | Description |
|---------|-------------|
| **Live data collection** | Fetches generation mix, solar PV, system prices and regional carbon intensity from open APIs |
| **Exploratory analysis** | Stacked generation mix, solar profile, regional carbon intensity by DNO zone |
| **PyPSA network** | 7-node GB model with generators, transmission lines, and interconnectors to France, Belgium, Netherlands, Norway and Denmark |
| **Zonal simulation** | Copper-plate dispatch (no line limits) → uniform national price |
| **Nodal simulation** | Line-constrained OPF → location marginal prices (LMPs) per region |
| **Congestion analysis** | Line loading %, congestion rent (£ uplift from nodal vs zonal) |
| **Geographic price map** | Nodal prices plotted on approximate GB lat/lon — Scotland cheap, London/SE expensive |
| **Merit order effect** | Renewable penetration vs price correlation |
| **Interconnector flows** | IFA, BritNed, NSL, Viking etc. bidirectional flow profiles |
| **Interactive dashboard** | 4-panel Plotly dashboard (generation mix, solar, nodal prices, line loading) |

### Key insight — GB vs Germany

The German notebook illustrates the difference between its **multi-zone** day-ahead market and a theoretical nodal price. GB currently operates a **single national pricing zone** (N2EX / EPEX SPOT), so the nodal simulation here reveals the hidden congestion that uniform pricing masks — most visibly on the **Scotland → N. England B6 boundary**, where Scottish wind surplus is constrained south by limited transmission capacity.

---

## Data sources

| Source | Auth required | What it provides |
|--------|:-------------:|-----------------|
| [UK Carbon Intensity API](https://api.carbonintensity.org.uk) | None | Half-hourly generation mix %, regional carbon intensity |
| [Sheffield Solar PV_Live](https://api.pvlive.uk) | None | Half-hourly national solar PV generation (MW) |
| [Elexon BMRS API](https://developer.data.elexon.co.uk/) | Free API key | System buy/sell prices, generation by fuel type |
| [National Grid ESO Data Portal](https://data.nationalgrideso.com) | Free token | Demand outturn, wind generation, constraints |
| [ENTSO-E Transparency](https://transparency.entsoe.eu) | Email request | Cross-border interconnector flows |

Generator capacity data is sourced from the NESO FES 2023 and Elexon registered plant list. For a higher-fidelity transmission model, [PyPSA-GB](https://github.com/andrewlyden/PyPSA-GB) provides the full 400 kV network.

---

## Getting started

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

> The free solver **HiGHS** is included via `highspy`. No commercial solver needed.

### 2. Set your API key (optional but recommended)

The Carbon Intensity and PV_Live sections work with no credentials. For system prices and generation-by-fuel from Elexon, register free at [developer.data.elexon.co.uk](https://developer.data.elexon.co.uk/) and add your key:

```bash
cp .env.example .env
# edit .env and set ELEXON_API_KEY=your_key_here
```

Or export it in your shell before launching Jupyter:

```bash
export ELEXON_API_KEY=your_key_here
```

### 3. Launch the notebook

```bash
jupyter lab uk_day_ahead_market.ipynb
```

By default the notebook analyses **yesterday's** settlement date. Change `ANALYSIS_DATE` in Section 0 to any date within the last 13 months.

---

## Network topology

```
        [Scotland]  ←──── wind surplus, hydro, NSL interconnector (Norway)
             │
    B6 boundary (historically most congested corridor)
             │
        [N_England] ←──── nuclear (Heysham), offshore wind, Viking IC (Denmark)
           /   \
   [NW_England] [Midlands] ←── gas, solar, Drax biomass
        │            │
     [Wales]      [London] ←── gas, Sizewell nuclear, Thames offshore, BritNed/NEMO ICs
                     │
                [SE_England] ←── solar, IFA/IFA2/ElecLink (France)
```

---

## Extending the notebook

| Extension | How |
|-----------|-----|
| Full 400 kV network | Install [PyPSA-GB](https://github.com/andrewlyden/PyPSA-GB) and swap the 7-node stub |
| Day-ahead auction prices | Add Elexon `GET /datasets/DAP` endpoint |
| Battery / pumped hydro | Add `StorageUnit` components in PyPSA |
| Wind forecast scenarios | Pull NESO B1440 wind forecast; run OPF under multiple scenarios |
| Multi-day analysis | Loop over settlement dates; plot price volatility or renewable curtailment |
| Capacity expansion | Set `p_nom_extendable=True` on wind/solar; run long-run OPF |
| Live visualisation | Compare OPF results against [kilowatts.io](https://www.kilowatts.io) or [Electricity Maps GB](https://app.electricitymaps.com/map/zone/GB/live/fifteen_minutes) |

---

## Related resources

- [Pypsa-Day-Ahead-Market-Notes](https://github.com/Laveet/Pypsa-Day-Ahead-Market-Notes) — original German notebook this work is based on
- [PyPSA documentation](https://pypsa.readthedocs.io)
- [PyPSA-GB](https://github.com/andrewlyden/PyPSA-GB) — full GB transmission model
- [kilowatts.io](https://www.kilowatts.io) — live GB dispatch visualisation
- [Electricity Maps](https://app.electricitymaps.com/map/zone/GB/live/fifteen_minutes) — live GB carbon intensity
- [Renewables Map](https://renewables-map.robinhawkes.com) — UK renewables plant map
- [ENTSO-E Map Viewer](https://www.entsoe.eu/data/map/) — European transmission data

---

## License

MIT
