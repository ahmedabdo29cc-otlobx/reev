# REEV

REEV is an AI coding agent for Android that runs on the phone itself. The agent harness (session
engine, tool runtime, protocol layer, on-device search, workflow engine) is Rust, compiled into
`libreev_android.so` and shipped inside the APK. The UI is Flutter. A session does not need a PC,
and the phone is not a remote control for one.

REEV is a port of Z.ai's ZCode (Node, React, Capacitor) to a Rust core with a Flutter frontend.
The Rust crates are rewrites of the ZCode CLI session engine, tool layer, model layer and workflow
engine; the Flutter packages are rewrites of its React UI.

## What it does

**Agent sessions on the device.** The app connects to a REEV hub over WebSocket and runs the agent
against a workspace on the phone: read, write and patch files, run shell commands in a terminal,
grep and glob, fetch the web, call MCP servers over stdio, and keep a todo list. Sessions carry a
typed event stream the UI renders as it arrives.

**Approval modes.** `default`, `guarded`, `plan`, `twop`, `yolo`, using the wire ids the session
engine already speaks. Tool calls that need approval surface as cards in the timeline.

**Sub-agents.** A session can spawn sub-agents with their own context, a mailbox for results, and a
depth limit, so a large task can run in parallel without one context growing unbounded.

**Timeline and code UI.** Streaming markdown (code blocks, math, bidi text), tool-call cards,
unified diff viewer, task list, and per-turn rewind.

**Workspace tools.** File explorer and code viewer, git pane (commit, push, branch switch, graph,
diff entry points), terminal, previews for DOCX/PPTX/XLSX/PDF/images/video, plugin marketplace,
settings, onboarding.

**Model providers.** Z.AI / BigModel / GLM, plus Anthropic-compatible and OpenAI-compatible
endpoints (chat and responses APIs, streaming), with retries, usage accounting and fallback to the
next provider when one fails. Account sign-in for ChatGPT, Copilot, Qwen and xAI is available as an
alternative to API keys.

**Search and history on device.** SQLite FTS5 over sessions and messages with Arabic-aware
normalization, plus semantic search over sessions and code (hashed embeddings, int8 vectors in a
Rust-owned SQLite file, hybrid fusion with FTS5). Rewind snapshots are content-addressed and kept
per turn, with a 30-day retention window, and a session can be exported to and imported from a
single file.

**Arabic and English.** Arabic is the default locale, English is the other. Layout, design tokens
and search are RTL-aware.

## How it is built

`backend/` is a Cargo workspace of 22 crates with `unsafe_code = "forbid"`. The release profile is
sized for a native library that ships inside an APK (`opt-level = "z"`, thin LTO, stripped).

| Crate | Role |
| --- | --- |
| `reev-agent-core` | Agent loop and session engine, in process, no child process |
| `reev-agent-tools` | Tool runtime: Bash, Read, Write, Edit, ApplyPatch, Grep, Glob, LS, TodoWrite, plan mode, Skill, WebFetch/WebSearch, MCP stdio client, permission model |
| `reev-agent-models` | Provider clients: Z.AI/BigModel/GLM, Anthropic-compatible, OpenAI-compatible, streaming, retries, usage |
| `reev-agent-auth` | Subscription/account sign-in: ChatGPT, Copilot, Qwen, xAI |
| `reev-protocol` | REEV v4 wire protocol: typed frames, 35 command types, handshake, snapshot/delta assembler, JSON over WebSocket |
| `reev-hub` | Hub bootstrap: registers every host service channel |
| `reev-services` | Host services: credential store, settings, OAuth session store, provider config, model selection, channel RPC |
| `reev-context` | Context engine: token estimate, tool-output trimming, read dedupe, compaction, request builder |
| `reev-data`, `reev-index` | Data layer: migrator, task scopes, project storage, session index |
| `reev-fts`, `reev-search`, `reev-highlight` | FTS5 index, hybrid semantic search, tree-sitter highlight and diagnostics |
| `reev-snapshots` | Content-addressed rewind snapshots with restore and retention |
| `reev-workflow` | Dynamic workflow engine: deterministic run state machine, journal, replay and resume |
| `reev-android` | On-device host: starts the hub in process and exposes a C ABI / JNI surface |
| `reev-supervisor`, `reev-cli`, `reev-core`, `reev-extensions` | Process supervision, CLI entry point, shared core, extension surface |

The app side is `app/` (Flutter shell: routing, theme, l10n entry point, dock) plus 20 local
packages under `packages/`: `reev_design` (design tokens generated from the original web
stylesheet, Zai Light and Zai Dark), `reev_l10n` (ar + en), `reev_state` (Riverpod state and the
WebSocket transport), `reev_session_pane`, `reev_timeline_rows`, `reev_tool_cards`,
`reev_composer`, `reev_markdown`, `reev_diff_viewer`, `reev_code`, `reev_file_explorer`,
`reev_git`, `reev_review`, `reev_settings`, `reev_screens`, `reev_onboarding`,
`reev_doc_preview`, `reev_pdf_preview`, `reev_media_preview`, `reev_file_icons`.

Native library: `cargo ndk` builds `libreev_android.so` for `arm64-v8a` and `x86_64` and stages it
into `app/android/app/src/main/jniLibs`. The app is 64-bit only, `minSdk 26`.

## Repository layout

```
app/          Flutter app shell (lib/screens, lib/shell, lib/l10n)
packages/     20 Flutter packages used by the app
backend/      Rust workspace: crates/, docs/, rpc-fixtures/, tests/, assets/builtin_skills/
scripts/      build-native.sh (Rust lib into jniLibs), build-builtin-skills.mjs
.github/      workflows: linux-gates, android-debug-apk, dart-test, goldens, emu
```

## Build and run

Prerequisites: Rust (see `backend/rust-toolchain.toml`), Flutter 3.50.x, Android SDK with NDK r26+,
`cargo-ndk`.

```bash
# Rust core and its test suites
cd backend && cargo test --workspace

# Native library for Android (arm64-v8a + x86_64) into the app's jniLibs
export ANDROID_NDK_HOME=/path/to/ndk
./scripts/build-native.sh

# Flutter app: dependencies, tests, APK
cd app && flutter pub get && flutter test
flutter build apk --release --target-platform android-arm64
```

Some WebSocket fixture tests read their fixtures from the Rust crate and need `REEV_FIXTURES`
pointed at `backend/crates/reev-protocol/tests/fixtures` (see `.github/workflows/linux-gates.yml`).

Tests: 310 Rust test files under the crates' `tests/` directories and 393 Dart test files in the
app and packages, including golden-image tests for the design system and screens. CI runs the Dart
suites on Linux (`linux-gates`), builds the debug APK (`android-debug-apk`), regenerates goldens and
drives the emulator lane.

## Status

The port is in progress and the tree reflects that: some surfaces are complete, some are skeletons,
and the tests that gate them are not all green.

- Release builds use the debug signing config (`app/android/app/build.gradle.kts`), so APKs are not
  store-ready.
- Only direct hub connections are supported. The desktop relay pairing link
  (`.../remote/v4?sid=...`) is detected and refused with a message.
- The Node server bundle (`server/entry-http.cjs`, staged into `assets/node-assets` at build time)
  is not committed. The APK lane builds the hub with `--no-default-features`, which leaves the Node
  supervisor out of the on-device build.
- There is no LICENSE file in this repository yet. Check the upstream ZCode license before
  redistributing anything derived from it.
