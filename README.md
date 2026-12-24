# Helm Charts

A collection of Helm charts for self-hosted applications, built on the [bjw-s common library chart](https://bjw-s-labs.github.io/helm-charts/).

## Charts

<!-- charts-table-start -->
| Chart | Version | Description |
|-------|---------|-------------|
| [adguard-home](charts/adguard-home) | `0.14.1` | DNS-level ad and tracker blocking with optional Prometheus exporter |
| [adventurelog](charts/adventurelog) | `1.4.1` | Self-hosted travel companion to log trips, plan itineraries, and map your adventures |
| [akvorado](charts/akvorado) | `0.10.0` | NetFlow/IPFIX/sFlow collector with ClickHouse analytics |
| [arr-stack](charts/arr-stack) | `0.19.2` | Media automation stack with Sonarr, Radarr, Prowlarr, Bazarr, Flaresolverr, Configarr, and UmlautAdaptarr |
| [carconnectivity](charts/carconnectivity) | `0.6.0` | Car telemetry data retrieval with plugin support (VW, ABRP, WebUI) |
| [dawarich](charts/dawarich) | `0.24.0` | Self-hosted location history tracker and Google Timeline alternative |
| [emby](charts/emby) | `0.5.0` | Emby media server for streaming movies, TV, music, and more |
| [evcc](charts/evcc) | `0.4.0` | Local EV charging and home energy management |
| [flowcus](charts/flowcus) | `0.6.0` | Lightweight NetFlow/IPFIX collector with embedded web UI and columnar storage |
| [freeradius](charts/freeradius) | `0.5.0` | FreeRADIUS server with LDAP backend for WPA Enterprise and MAC authentication |
| [ghostfolio](charts/ghostfolio) | `0.84.0` | Open source wealth management software |
| [home-assistant-matter-hub](charts/home-assistant-matter-hub) | `0.6.0` | Matter bridge for Home Assistant with mDNS support via Layer 2 network attachment |
| [homeassistant](charts/homeassistant) | `1.32.0` | Home automation platform with optional LDAP, Matter bridge, and CNPG database support |
| [homepage](charts/homepage) | `0.20.0` | Customizable application dashboard for your homelab |
| [immich-public-proxy](charts/immich-public-proxy) | `0.8.0` | Public sharing proxy for Immich |
| [immich](charts/immich) | `0.33.0` | Self-hosted photo and video backup solution with machine learning |
| [invidious](charts/invidious) | `0.21.4` | Privacy-focused alternative YouTube frontend with companion service and PostgreSQL |
| [jellyfin](charts/jellyfin) | `0.6.0` | Free software media server for streaming movies, TV, music, and more |
| [joplin](charts/joplin) | `0.4.0` | Self-hosted sync server for the Joplin note-taking app |
| [linkwarden](charts/linkwarden) | `0.17.3` | Self-hosted collaborative bookmark manager to collect, organize and archive webpages |
| [llama-cpp](charts/llama-cpp) | `0.3.0` | Run a llama.cpp server with a cached GGUF model |
| [mealie](charts/mealie) | `0.42.0` | Self-hosted recipe manager and meal planner |
| [mikrotik-mcp](charts/mikrotik-mcp) | `0.3.0` | MCP server for managing MikroTik RouterOS devices over SSH, exposed over HTTP behind a Gateway API HTTPRoute. |
| [mosquitto](charts/mosquitto) | `0.6.0` | Eclipse Mosquitto MQTT broker with TLS and password authentication |
| [mtls-socks](charts/mtls-socks) | `0.5.0` | SOCKS5 proxy exposed only over mutually-authenticated TLS via ghostunnel, with cert-manager-issued per-user client certificates |
| [music-assistant](charts/music-assistant) | `0.8.1` | Music Assistant - free, opensource Media player for your local music and online music providers |
| [netra](charts/netra) | `0.6.0` | ASN traffic analysis dashboard for NetFlow/IPFIX flow data |
| [paperless](charts/paperless) | `0.93.3` | Document management system with OCR and full-text search |
| [powerdns-auth](charts/powerdns-auth) | `0.12.0` | PowerDNS authoritative DNS server with LMDB backend and external-dns support |
| [powerdns-recursor](charts/powerdns-recursor) | `0.6.0` | PowerDNS recursive DNS resolver with DNSSEC validation |
| [qbittorrent](charts/qbittorrent) | `0.9.0` | BitTorrent client with web UI and optional VPN (gluetun) sidecar |
| [samba](charts/samba) | `0.6.0` | Multi-user Samba SMB file server with per-share encryption and Time Machine support |
| [searxng](charts/searxng) | `0.4.0` | Privacy-respecting metasearch engine |
| [skel](charts/skel) | `0.6.0` | Skeleton chart template for creating new charts |
| [splitpro](charts/splitpro) | `0.7.0` | SplitPro — self-hosted open source alternative to Splitwise for sharing expenses |
| [sure](charts/sure) | `0.2.4` | Self-hosted personal finance and budgeting app (community fork of Maybe Finance) |
| [tuwunel](charts/tuwunel) | `0.4.0` | Tuwunel Matrix homeserver (successor to conduwuit), hardened and configured via TOML |
| [vikunja](charts/vikunja) | `0.11.2` | Self-hosted to-do list and task management application |
| [wanderer](charts/wanderer) | `0.19.0` | Self-hosted trail database and route planner for hiking, biking and other outdoor activities |
| [wyoming](charts/wyoming) | `0.6.1` | Wyoming speech services for Home Assistant Assist |
| [zigbee2mqtt](charts/zigbee2mqtt) | `0.17.0` | Zigbee-to-MQTT bridge for smart home devices |
<!-- charts-table-end -->

## Usage

Charts are published as OCI artifacts. To install a chart:

```bash
helm install <release-name> oci://ghcr.io/swagner-de/charts/<chart-name> --version <version>
```

For example:

```bash
helm install mealie oci://ghcr.io/swagner-de/charts/mealie --version 0.15.0
```

To customize the installation, create a `values.yaml` file and pass it during install:

```bash
helm install mealie oci://ghcr.io/swagner-de/charts/mealie --version 0.15.0 -f values.yaml
```

## Security Scanning

Container images used by all charts are scanned weekly for CVEs. Findings are uploaded to the [GitHub Security tab](../../security/code-scanning) with a combined risk score that weighs real-world exploitability (EPSS + CISA KEV) against raw CVSS impact.

See [docs/cve-risk-scoring.md](docs/cve-risk-scoring.md) for details on the scoring methodology.

## Architecture

All charts use the [bjw-s common library chart](https://bjw-s-labs.github.io/helm-charts/) (v4.x) as their base dependency. Each chart has a single `templates/hardcoded.yaml` that defines sensible defaults which are merged with user-provided values at render time.

Charts that require databases support both packaged [PostgreSQL](https://github.com/cloudpirates/helm-charts)/[Redis](https://github.com/cloudpirates/helm-charts) subcharts and [CloudNativePG](https://cloudnative-pg.io/) (CNPG) operator-managed clusters.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new charts, testing, and submitting changes.

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.
