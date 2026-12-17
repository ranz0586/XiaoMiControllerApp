# Contributor instructions

## Purpose

Build an Android application for monitoring and controlling Xiaomi air purifiers, using `D:\GitHub\XioamiApp` as the baseline. Work in `D:\GitHub\XiaoMiControllerApp`. Treat the original project as a reference; do not modify it, copy its saved credentials, or interrupt its services unless the user asks.

## Canonical context

- KOS router: `D:\Ranz Knowledge OS\AGENTS.md`
- Project context: `D:\Ranz Knowledge OS\02 - Projects\Active\XiaoMiControllerApp\PROJECT-CONTEXT.md`
- Current handoff: `D:\Ranz Knowledge OS\02 - Projects\Active\XiaoMiControllerApp\handoff.md`

Read and follow these authorities before work, including their Graphify, coding checks, handoff and permission rules. KOS owns notes and decisions; this repository owns code. If KOS is unavailable, report the continuity gap and follow repository guidance; this does not grant publishing or deployment permission.

## Architecture

- Implemented: React + TypeScript + Capacitor, a local Java plugin, embedded Python 3.11/Chaquopy and python-miio. Android talks directly to purifiers; no computer or HTTP backend is required.
- Source: `capacitor.config.ts`, `android/app/src/main/java/com/airstudio/purifier/PurifierPlugin.java`, and `native/python/purifier_adapter.py`. See `docs/ARCHITECTURE.md` for build constraints.
- The inherited localhost FastAPI backend is a separate desktop development path. Keep native and HTTP transports separate from UI/protocol logic.
- Tokens and history use AES-GCM in private no-backup storage with Android Keystore; native public results must never expose tokens.
- The original 1.0 APK has recorded user acceptance. Later versions have only the verification recorded in the acceptance documents; do not transfer phone acceptance to an untested revision or claim production readiness or all-model coverage. Read `GOALS.md` and `docs/PHONE_VALIDATION.md` for evidence and limitations. Verify official SDK/plugin requirements before version changes.

## Preserve behavior

- Load configured purifiers at startup. Demo mode is for an empty configuration or explicit user selection.
- Display connection errors; never silently replace failed live readings with demo data.
- Preserve readings, history, filter care, power, modes, and supported optional controls.
- PM2.5 is a concentration in micrograms per cubic meter, not a regulatory AQI score.
- Disable unsupported controls and keep unknown device properties visibly unknown.
- Read back device state after commands; prevent stale polling responses from overwriting newer state.
- Preserve polling suspension on Android pause/background and refresh/reconnection on resume.

## Network and credentials

- The inherited backend binds to localhost and checks hosts/origins. The phone's localhost is not the computer's backend address.
- Add explicit backend address configuration, authentication, transport security, and deliberate host/origin handling before enabling LAN access. Do not blindly allow all hosts/origins or expose an unauthenticated control API.
- Keep Android secrets in native encrypted storage; the desktop backend retains its own server-side token boundary.
- Never log or commit tokens, passwords, databases, `.env` secrets, keystores, or signing credentials. Use fake values in examples and tests.
- The original user's legacy `miiocli airpurifier` integration is a working compatibility reference. Do not invent model mappings.
- A restricted agent sandbox can block purifier traffic despite a working CLI in a normal terminal. Check process network access before asking the user to replace working credentials.

## Implementation and validation

- Read relevant source and guidance before editing. Keep changes focused and reuse existing behavior where appropriate.
- Use `rg` for searches and workspace-local caches when required. Use `npm.cmd` when PowerShell policy blocks `npm.ps1`.
- Use a full Python runtime. The original backend was verified on Python 3.11; Python 3.14 remains unverified.
- Run `npm run build`, `npm test`, `.\.venv\Scripts\python.exe -m pytest backend native/tests -q`, and `node node_modules/@playwright/test/cli.js test` for the affected web/adapter flows. See README for APK/lint/instrumentation commands. Native changes need appropriate build/runtime checks; report unavailable phone/emulator checks rather than claiming a pass.
- If pytest temp/cache permissions fail, use `--basetemp <new-writable-scratch-directory> -o cache_dir=<writable-cache-directory>`; do not change saved device state or global permissions.
- Automated tests must use fake hardware clients and temporary databases. Do not send real device control commands as tests without user authorization.
- Keep signing credentials outside version control; distinguish debug builds from release readiness.
- Document setup, start/stop commands, tested environments, and unresolved limitations.

## Progress

Maintain `GOALS.md` as the repository acceptance checklist; save current cross-session progress in the KOS handoff. Distinguish proposed, implemented, tested, and physically verified behavior. Do not mark Android or hardware goals complete from inherited source or mocks alone.

User instructions take precedence over this file. Routine reversible work within the requested scope does not require repeated confirmation.
