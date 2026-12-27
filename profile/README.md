<p align="center">
  <img src="banner.png.png" alt="Triton Ocean Systems" width="100%">
</p>

<p align="center">
  <b>Clear, real-time visibility into water conditions and flooding.</b>
</p>

---

## Why we exist

Coastal communities, boaters, and local operators need clear, real-time visibility into water conditions and flooding without waiting for slow reports. Public gauges, weather alerts, and agency cameras already exist, but they are scattered across sites that are hard to read in the moment. People on the water and on the shore need one plain picture of what is happening now.

Triton Ocean Systems turns fragmented waterways, rivers, bay, and coastal feeds into one clear operating picture. We are building a platform to combine public data with modular sensing nodes for future deployments along coastlines, on vessels and offshore.

We are an early-stage company based in South Florida. Our main focus right now is **SeaVant**, the coastal and waterway intelligence platform that turns verified public data and community reports into updates people can use.

Triton Ocean Systems is a [Deep Blue Ventures](https://github.com/Deep-Blue-Ventures) company.

## SeaVant

SeaVant is the main product focus. It has four pillars:

| Pillar | What it does |
|---|---|
| **SeaVant Live** | Real-time coastal and waterway conditions combining verified public NOAA, USGS, and NWS gauges with 2,100+ live public agency cameras across 47 states. |
| **Ask SeaVant** | Plain-English answers about local coastal and waterway conditions. |
| **Community reporting** | Crowdsourced local water, flooding, and hazard reports from people on the ground. |
| **SeaVant Professional** | Operational visibility and alerts for marinas, HOAs, municipalities, and commercial operators. |

## Live today

As of December 26, 2026, SeaVant runs on public agency data: NOAA, USGS, NWS, and state DOT and coastal agency cameras. Triton sensors are in development and not yet deployed.

- Daily US flood and waterway monitoring on verified public NOAA, USGS, and NWS gauges, plus 2,100+ live public agency cameras across 47 states.
- Community-driven monitoring: 235+ unique community-requested locations across 12 states tracked from resident and boater requests.
- Regional community expansion: **Triton Europe** ([Facebook](https://www.facebook.com/profile.php?id=61598154268805)) alongside US coastal coverage.
- Long-form updates and field writing: **Triton Ocean Systems Substack** ([https://tritonoceansystems.substack.com](https://tritonoceansystems.substack.com)) and **Field Notes** ([https://jorgefieldnotes.substack.com](https://jorgefieldnotes.substack.com)).
- Website: [https://triton.blue](https://triton.blue)
- Live nationwide public cameras: [https://triton.blue/cameras/](https://triton.blue/cameras/)
- Community waterway reporting: [https://triton.blue/report/](https://triton.blue/report/)
- Support the mission on Patreon: [https://www.patreon.com/c/TritonOceanSystems](https://www.patreon.com/c/TritonOceanSystems)

## Hardware and platform roadmap

The following hardware and platform work is **in development and not yet deployed**. Triton sensors are not in the field.

| Project | Role | Status |
|---|---|---|
| **WaterNet** | Distributed water quality monitoring | In development |
| **BeachNode** | Fixed coastal environmental observation | In development |
| **SeaLink** | Modular marine environmental observation. **Node 001** is the first reference prototype under development | In development |
| **SeaVant** | Coastal and waterway intelligence platform that these systems will feed | Live on public data today |
| **Triton Atlas** | Geospatial intelligence and visualization | In development alongside SeaVant |

WaterNet, BeachNode, and SeaLink Node 001 are planned to feed SeaVant, with Triton Atlas for maps and geospatial views. Until those systems are deployed, SeaVant continues to run on public agency data and community reports.

## How it fits together

Public data and community reports feed SeaVant and Triton Atlas today. Future hardware is shown as in development and is not yet deployed.

```mermaid
flowchart LR
    subgraph Live["Live today"]
        G["Public Data<br/>NOAA, USGS, and NWS gauges"]
        CAM["Public Agency Cameras"]
        R["Community Reports"]
    end
    subgraph Future["Future Hardware, in development"]
        W["WaterNet"]
        B["BeachNode"]
        S["SeaLink Node 001"]
    end
    SV["SeaVant"]
    AT["Triton Atlas"]
    G --> SV
    CAM --> SV
    R --> SV
    W --> SV
    B --> SV
    S --> SV
    G --> AT
    CAM --> AT
    R --> AT
    W --> AT
    B --> AT
    S --> AT
```

## Repositories

| Repository | |
|---|---|
| [**triton-observation-schema**](https://github.com/Triton-Ocean-Systems/triton-observation-schema) | Open JSON Schema for ocean observation records with built-in provenance. Public, Apache-2.0. |

Core application and hardware repositories are private while in active development. Partner and investor access is available on request.

## Work with us

- **Boaters, residents, and local communities:** use SeaVant Live, Ask SeaVant, and community reporting on [triton.blue](https://triton.blue).
- **Marinas, HOAs, municipalities, and commercial operators:** ask about SeaVant Professional for operational visibility and alerts.
- **Researchers and agencies:** interested in data partnerships or shared public feeds.
- **Investors and partners:** interested in the company and the SeaVant roadmap.

Reach us at **hello@triton.blue**.

<p>
  <a href="https://www.instagram.com/tritonoceansystems"><img src="https://img.shields.io/badge/Instagram-tritonoceansystems-0a2a43?logo=instagram&logoColor=white" alt="Instagram"></a>
  <a href="https://www.youtube.com/@TritonOceanSystems"><img src="https://img.shields.io/badge/YouTube-TritonOceanSystems-0a2a43?logo=youtube&logoColor=white" alt="YouTube"></a>
</p>

<sub>© Triton Ocean Systems, a <a href="https://github.com/Deep-Blue-Ventures">Deep Blue Ventures</a> company. All rights reserved.</sub>
