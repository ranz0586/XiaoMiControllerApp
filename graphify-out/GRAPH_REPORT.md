# Graph Report - XiaoMiControllerApp  (2026-10-18)

## Corpus Check
- Corpus is ~19,440 words - fits in a single context window. You may not need a graph.

## Summary
- 357 nodes · 585 edges · 26 communities (10 shown, 16 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 14 edges (avg confidence: 0.87)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Local Purifier Discovery
- Desktop API and Storage
- Build and Runtime Dependencies
- Frontend and Transport
- Secure Storage and Instrumentation
- Android Native Bridge
- Native Adapter Tests
- Desktop API Tests
- Architecture and Delivered Features
- TypeScript Compiler Settings
- Development Toolchain
- Android Activity Lifecycle
- Validation and Contributor Rules
- Desktop Backend Architecture
- Python Test Dependencies
- HTML App Entrypoint

## God Nodes (most connected - your core abstractions)
1. `App()` - 21 edges
2. `PurifierPlugin` - 13 edges
3. `db()` - 12 edges
4. `route()` - 12 edges
5. `compilerOptions` - 12 edges
6. `payload()` - 10 edges
7. `isAndroid()` - 10 edges
8. `scan()` - 10 edges
9. `request()` - 10 edges
10. `control()` - 9 edges

## Surprising Connections (you probably didn't know these)
- `discovery_request()` --calls--> `route()`  [EXTRACTED]
  backend/app.py → native/python/purifier_adapter.py
- `Historical React/Capacitor plus separate FastAPI backend proposal` --conceptually_related_to--> `Standalone Capacitor Java bridge with embedded Python`  [EXTRACTED]
  AGENTS.md → docs/ARCHITECTURE.md
- `Optional isolated native instrumentation procedure` --implements--> `Fake-hardware testing and evidence-specific acceptance`  [INFERRED]
  docs/PHONE_VALIDATION.md → AGENTS.md
- `Version 1.0.5 automatic fan-level application` --implements--> `Visible-activity polling, serialized requests and stale-response guards`  [INFERRED]
  GOALS.md → docs/ARCHITECTURE.md
- `Version 1.0.6 confirmed filter reset with authoritative readback` --implements--> `Visible-activity polling, serialized requests and stale-response guards`  [INFERRED]
  GOALS.md → docs/ARCHITECTURE.md

## Import Cycles
- None detected.

## Communities (26 total, 16 thin omitted)

### Community 0 - "Local Purifier Discovery"
Cohesion: 0.06
Nodes (24): PurifierListener, scan(), scan_mdns(), verified_model(), AdapterError, client(), control(), dispatch() (+16 more)

### Community 1 - "Desktop API and Storage"
Cohesion: 0.08
Nodes (26): add_device(), add_discovered_purifier(), client(), Command, control(), db(), device_lock(), device_status() (+18 more)

### Community 2 - "Build and Runtime Dependencies"
Cohesion: 0.05
Nodes (32): config, dependencies, @capacitor/android, @capacitor/app, @capacitor/core, @fontsource/dm-sans, @fontsource/manrope, lucide-react (+24 more)

### Community 3 - "Frontend and Transport"
Cohesion: 0.13
Nodes (28): Action, api(), demoDevices, demoHistory(), demoReading(), Device, Reading, DiscoveryPanel() (+20 more)

### Community 6 - "Native Adapter Tests"
Cohesion: 0.18
Nodes (12): add(), FakePurifier, request(), state(), test_command_returns_real_readback_and_history(), test_filter_reset_support_rejection_and_authoritative_readback(), test_invalid_commands_never_reach_hardware(), test_network_error_never_discloses_token_or_discards_saved_config() (+4 more)

### Community 7 - "Desktop API Tests"
Cohesion: 0.18
Nodes (12): api(), fake_purifier(), payload(), test_actual_library_clients_construct_for_both_protocols(), test_bad_commands_never_reach_hardware(), test_controls_use_correct_protocol_enum_and_read_back(), test_credentials_are_private_and_persisted(), test_cross_site_and_rebinding_blocked() (+4 more)

### Community 8 - "Architecture and Delivered Features"
Cohesion: 0.15
Nodes (16): Historical React/Capacitor plus separate FastAPI backend proposal, python-miio 0.5.12 dependency, Authenticated mDNS discovery with private expiring candidates, AES-GCM private state with Android Keystore, Standalone Capacitor Java bridge with embedded Python, Explicit Wi-Fi IPv4 binding and scoped multicast lock, User-reported original 1.0 acceptance on Android 16 and Xiaomi 2S China, Version 1.0.5 automatic fan-level application (+8 more)

### Community 9 - "TypeScript Compiler Settings"
Cohesion: 0.14
Nodes (13): compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib, module, moduleResolution, noEmit (+5 more)

### Community 10 - "Development Toolchain"
Cohesion: 0.22
Nodes (9): devDependencies, @capacitor/cli, @playwright/test, @types/react, @types/react-dom, typescript, vite, @vitejs/plugin-react (+1 more)

### Community 12 - "Validation and Contributor Rules"
Cohesion: 0.50
Nodes (3): Contributor contract and original-project isolation, Optional isolated native instrumentation procedure, Build and isolated verification commands

## Knowledge Gaps
- **15 isolated node(s):** `@capacitor/android`, `@types/react`, `@types/react-dom`, `typescript`, `Contributor contract and original-project isolation` (+10 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 141 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **16 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `PurifierPlugin` connect `Android Native Bridge` to `Secure Storage and Instrumentation`?**
  _High betweenness centrality (0.034) - this node is a cross-community bridge._
- **What connects `@capacitor/android`, `@types/react`, `@types/react-dom` to the rest of the system?**
  _15 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Local Purifier Discovery` be split into smaller, more focused modules?**
  _Cohesion score 0.06019871420222092 - nodes in this community are weakly interconnected._
- **Should `Desktop API and Storage` be split into smaller, more focused modules?**
  _Cohesion score 0.07541478129713423 - nodes in this community are weakly interconnected._
- **Should `Build and Runtime Dependencies` be split into smaller, more focused modules?**
  _Cohesion score 0.05405405405405406 - nodes in this community are weakly interconnected._
- **Should `Frontend and Transport` be split into smaller, more focused modules?**
  _Cohesion score 0.1251778093883357 - nodes in this community are weakly interconnected._
- **Should `Secure Storage and Instrumentation` be split into smaller, more focused modules?**
  _Cohesion score 0.08712121212121213 - nodes in this community are weakly interconnected._

## Coverage and provenance

Generated locally on 2026-10-18 (Asia/Singapore) from 34 code files and 7 documents. No third-party model API was used. Documentation semantics and community names were produced by this Codex session; model token telemetry is unavailable, so displayed zero token counters are placeholders, not zero usage.

The scanner excluded .npmrc as sensitive. Existing privacy/build exclusions were retained, and generated Android launcher/splash PNG variants were excluded. No app code or device state was changed.

AST coverage is partial for android/app/build.gradle, android/app/capacitor.build.gradle and android/build.gradle. Ten files yielded no symbols (including test declaration callbacks, configuration files and PowerShell scripts); file nodes do not prove complete symbol coverage.

The health diagnostic reports 98 raw edges whose target symbols were absent from the extraction node list; the graph builder synthesizes 59 additional reference nodes. It also reports 21 same-endpoint edges merged in the default undirected view. All 606 original relationships are retained in extraction.json; see graph-health.json for details. Treat this as a navigation aid, not a complete or runtime-verified call graph.

graphify-out/ is generated in the working tree and is currently untracked; it was not added to .gitignore or committed.
