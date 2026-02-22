# aspen-dns

DNS record management layer for [Aspen](https://github.com/brittonr/aspen), extracted as a standalone repository.

## Crates

- **`aspen-dns`** — DNS record store, protocol server, client, and resolution engine built on top of Aspen's KeyValueStore.
- **`aspen-dns-plugin`** — WASM guest plugin for DNS record and zone management via Aspen's plugin system.

## Architecture

```text
Server Side (Aspen Cluster)                    Client Side
┌─────────────────────────────────────┐        ┌─────────────────────────────┐
│  DnsStore (API layer)               │        │  AspenDnsClient             │
│    ↓                                │        │    ↓                        │
│  KeyValueStore (set dns:* keys)     │        │  Local Cache                │
│    ↓                                │        │    ↑                        │
│  Raft Consensus                     │        │  iroh-docs sync             │
│    ↓                                │        │    ↑                        │
│  DocsExporter (existing)            │        │  P2P CRDT replication       │
│    ↓                                │        │    ↓                        │
│  iroh-docs namespace ─────── P2P CRDT sync ──┤  DnsProtocolServer          │
└─────────────────────────────────────┘        │  (UDP/TCP :5353)            │
                                               └─────────────────────────────┘
```

## Record Types

A, AAAA, CNAME, MX, TXT, SRV, NS, SOA, PTR, CAA — with wildcard resolution support.

## Dependencies

This repo depends on `aspen-core` and `aspen-testing` from the main Aspen repository via git dependencies.
