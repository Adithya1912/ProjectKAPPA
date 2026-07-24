# Project Kappa

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Status](https://img.shields.io/badge/Status-Alpha%20Testing-ff9800.svg)
![Mobile](https://img.shields.io/badge/Mobile-Flutter-02569B.svg)
![Backend](https://img.shields.io/badge/Backend-Node.js-339933.svg)
![Hosting](https://img.shields.io/badge/Hosted_on-Oracle_Cloud-F80000.svg)
![Build](https://img.shields.io/badge/Build-Ready-1D4ED8.svg)

Project Kappa is a GPS-native territory capture game where real-world movement shapes a persistent shared map. It is currently in alpha testing and combines the motivation of a fitness product with the tension, territory control, and social energy of a competitive location game.

The mobile client is built with Flutter, while the backend services are deployed on Oracle Cloud Infrastructure.

## Product Snapshot

- Move through the real world to influence territory.
- Capture, defend, and expand zones over time.
- Sync activity between a mobile client and backend game services.
- Visualize live territory state, progress, and play history.

## Core Architecture

```mermaid
flowchart LR
  subgraph Input["Input"]
    direction TB
    GPS["GPS Location"]
    UA["User Actions"]
    AUTH["Authentication"]
  end

  subgraph Mobile["Mobile"]
    direction TB
    FA["Flutter App"]
    SQ["Offline Storage"]
    LC["Local Cache"]
    FA --> SQ
    FA --> LC
  end

  subgraph Backend["Backend"]
    direction TB
    API["Backend API"]
    BAUTH["Authentication"]
    RS["Run Sessions"]
    WAPI["World API"]
    SYNC["Sync Service"]
    API --> BAUTH
    API --> RS
    API --> WAPI
    API --> SYNC
  end

  subgraph GameEngine["Game Engine"]
    direction TB
    TE["Territory Engine"]
    H3["Spatial Grid"]
    CL["Capture Logic"]
    FOW["Fog of War"]
    WS["World State"]
    TE --> H3
    TE --> CL
    TE --> FOW
    TE --> WS
  end

  subgraph Storage["Persistence"]
    direction TB
    DB["SQLite Database"]
    UD["User Data"]
    RUNS["Runs"]
    TERR["Territories"]
    DB --> UD
    DB --> RUNS
    DB --> TERR
  end

  subgraph Outputs["Outputs"]
    direction TB
    MAP["Live Territory Map"]
    STATS["Player Statistics"]
    AH["Activity History"]
    NOTIF["Notifications"]
  end

  GPS --> FA
  UA --> FA
  AUTH --> FA

  FA --> API
  SQ --> API
  LC --> API

  API --> TE
  SYNC --> TE
  WAPI --> WS

  TE --> DB

  DB --> MAP
  DB --> STATS
  DB --> AH
  DB --> NOTIF

  WS --> MAP
  WS --> STATS
  RS --> AH
  BAUTH --> NOTIF

  classDef engine fill:#111827,stroke:#F59E0B,stroke-width:3px,color:#FFFFFF;
  classDef mobile fill:#0F766E,stroke:#14B8A6,stroke-width:2px,color:#FFFFFF;
  classDef outputs fill:#1D4ED8,stroke:#60A5FA,stroke-width:2px,color:#FFFFFF;
  classDef neutral fill:#F3F4F6,stroke:#9CA3AF,stroke-width:1px,color:#111827;

  class TE,H3,CL,FOW,WS engine;
  class FA,SQ,LC mobile;
  class MAP,STATS,AH,NOTIF outputs;
  class GPS,UA,AUTH,API,BAUTH,RS,WAPI,SYNC,DB,UD,RUNS,TERR neutral;
```

## Repository Structure

- `backend/` - API, game loop, and simulation services
- `mobile/` - Flutter client for field play
- `frontend/` - web-facing product surfaces
- `docs/` - product, strategy, and technical notes
- `data/` - local datasets and generated artifacts
- `scripts/` - automation and utility scripts

## What This Repository Demonstrates

- Production-oriented mobile and backend architecture
- A reusable territory engine for location-driven play
- Offline-aware synchronization between client and server
- Clean product framing suitable for a flagship portfolio project

## Local Development

```bash
npm run dev
```

```bash
npm test
```
## Screenshot
## Alpha Testing UI
<img width="752" height="1600" alt="WhatsApp Image 2026-07-24 at 10 53 12" src="https://github.com/user-attachments/assets/35a7e0e6-0d86-4b61-a995-373a8adc3965" />
- Current alpha interface used during gameplay testing.sting

## Gameplay Loop

flowchart LR
A[Start Run] --> B[Move]
B --> C[Capture Territory]
C --> D[Sync Progress]
D --> E[Review Results]
