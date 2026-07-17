# RTK NTRIP Caster — GNSS Correction-Delivery Platform

A multi-tenant **NTRIP caster** and management platform that streams RTK correction data from a
network of base stations to field rovers — with a live station map, per-company access control and
connection monitoring. Built for an RTK-correction service provider.

**Role:** sole developer — the C caster core, the management platform, and deployment · **Status:** in production

`C (NTRIP caster core)` · `Python / Django` · `PostgreSQL` · `MapLibre` · `WireGuard` · `Docker` · `GitHub Actions`

> Screenshots are from the live system. The client's brand, company/tenant names, station coordinates
> and connection credentials are redacted. UI is Russian; captions are in English.

---

## Context

High-precision (centimetre-level) GNSS positioning needs a constant stream of **RTK corrections**:
fixed **base stations** compute corrections and publish them, and field **rovers** consume them in
real time over the **NTRIP** protocol to correct their own position. An operator running a network of
base stations across a region needs to: register stations and their NTRIP mountpoints, manage the
rovers (devices) that connect, control which company may use which base, and watch the whole network's
health. This platform is that control plane — plus the caster that does the actual streaming.

## Network at a glance

A live map of every base station across the region, with real-time online counts for stations and
connected devices.

![Station map with live status](img/01-station-map.png)
*Operations map — base stations across the region with live counters (stations online, devices online); the network's health on one screen.*

## Base stations & mountpoints

Every base station with its NTRIP **mountpoint**, owner (tenant), status and last activity — the
sources rovers subscribe to for corrections.

![Base stations list](img/02-base-stations.png)
*Base stations — each with its NTRIP mountpoint, live status (online / offline / never connected), connected-device count and last activity; filterable by owner and state. (Owner and coordinates redacted.)*

## Devices (rovers)

The rovers that connect to the caster: each with its NTRIP login, the base it's bound to, WireGuard
option and live connection status.

![Devices list](img/03-devices.png)
*Devices — field rovers with their NTRIP login, bound base station, WireGuard flag and status, scoped per company. (Logins and company names redacted.)*

---

## Architecture

```mermaid
flowchart LR
    BASE[Base stations<br/>RTK corrections] -->|RTCM| CASTER[NTRIP caster core<br/>C · real-time streaming]
    CASTER -->|NTRIP| ROVER[Field rovers<br/>cm-level position]
    MGMT[Management platform<br/>Django · multi-tenant] --- CASTER
    MGMT --> DB[(PostgreSQL<br/>stations · devices · access)]
    MGMT --> MAP[Live station map<br/>MapLibre]
    MGMT --> MON[Connection monitoring]
```

- **NTRIP caster core (C)** — the real-time piece that relays RTCM corrections from base stations to
  many concurrent rovers over NTRIP. Built on an established open-source NTRIP core, adapted and
  operationalised for this deployment (auth, mountpoint mapping, logging) — not written from scratch.
- **Multi-tenant management platform (Django)** — companies, base stations, mountpoints, devices and
  per-base access are all managed here, scoped per tenant, on top of PostgreSQL.
- **Access control** — which company (and which device) may pull from which base station is explicit;
  rovers authenticate with an NTRIP login tied to a tenant.
- **Networking & ops** — optional **WireGuard** for device connectivity; containerised deploy with
  GitHub Actions CI/CD and a documented rollback runbook.
- **Live map & monitoring** — station positions and online status on a MapLibre map; connection logs
  for who connected where and when.

## Tech stack

| Layer | Technology |
|-------|------------|
| Caster core | C (NTRIP / RTCM streaming, on an open-source core) |
| Management | Python, Django, PostgreSQL |
| Map | MapLibre GL |
| Networking | WireGuard |
| Infra | Docker, GitHub Actions, nginx |

## Results

- A working **RTK correction service**: a network of base stations delivering corrections to field
  rovers over NTRIP, in production.
- **Multi-tenant** — multiple companies share the caster, each with its own stations, devices and
  access, isolated from the others (~17 base stations across the region at the time of capture).
- Built **solo** end to end — the C caster core (on an open-source base), the multi-tenant management
  platform, access control, live map, monitoring and deployment.

## Part of a wider focus

Backend for systems that touch the physical world — GNSS/RTK here and in
[soil-penetrometer](https://github.com/VladimirFalkov) work, cameras and access control in
[access-control](https://github.com/VladimirFalkov) work.

## Honest notes

- The NTRIP caster core is an adaptation of an open-source C caster (auth, mountpoint mapping, ops
  hardening), not an implementation from scratch; the management platform, multi-tenancy and
  deployment are original.
- Built for a client; brand, tenant names, station coordinates and credentials are redacted. This
  repository documents the system and shows the interface — it does not publish source or customer data.
