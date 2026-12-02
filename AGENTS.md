# SelfishNet v2 — Project Rules & Context

> **Read this first.** Git history was intentionally rewritten on 2026-11-01 to purge
> ~200 MB of committed binaries, so this file — not the commit log — carries the project
> story, decisions and state. It is kept current after every working session.
>
> Deeper documents: `docs/REVAMP_BLUEPRINT.md` (master plan and defect catalogue),
> `docs/PROTOTYPE_POSTMORTEM.md` (why the prototype failed), `docs/WINDOWS_COMPATIBILITY.md`
> (OS contract), `docs/PENDING.md` (deferred work), `docs/ORIGINAL_FINDINGS.md`
> (verified mechanics of the 2007 original), `tools/README.md` (maintenance scripts).

## Project Rules

### Communication (every reply, plan, update or handover)

- **Keep answers concise: no walls of text.** Answer the actual question in the first 1–2 sentences; use short paragraphs or focused bullets. Expand only when asked, or when the detail changes the decision.
- **Never trade accuracy for brevity.** Investigate, reason and verify fully — conciseness applies to the communication, not the work. Report results, not activity.
- **Write for the owner.** State what changed, what was deliberately left alone, and what is still unresolved. Explain numbers and technical findings in plain language; separate verified facts from assumptions and estimates.
- **No filler.** Skip introductions, acknowledgements, repeated points, and narrating every file or command.
- **Ask only when needed.** Read the repo and docs first; make low-risk decisions that match existing conventions. Get owner approval for design, architecture, scope or content decisions.
- **Options come with a recommendation** and their practical difference.
- **Progress updates:** blockers and meaningful findings only; end with the next step or say none is needed.
- **Detail lives in docs.** Keep measurements, implementation notes and evidence in project documentation; reference the file or section instead of duplicating it in chat.

### Work rules

- Keep this file current after every milestone.
- **Do not rerun builds, tests, or publishing for a text-only/docs-only change.** Reuse existing verification; ask before any expensive rebuild.
- **If a request is ambiguous, ask before editing or rebuilding.** Do not guess and then spend a rebuild recovering from the misunderstanding.
- Do not commit the root executables; they are local, git-ignored build artifacts.
- Keep `README.md`, this file, and both guides (`GUIDE_EN.txt`, `GUIDE_ES.txt`) current when behavior changes.

---

# Project Context

## 1. What this project is

A from-scratch revamp of the classic **SelfishNet** LAN bandwidth controller (2007):
ARP discovery, bidirectional ARP spoofing, traffic shaping and per-device blocking, rebuilt as a
**portable Windows desktop app** with a modern UI.

- **Owner:** Fely. **Remote:** `https://github.com/jfelya/selfishnet-v2` (branch `main`).
- **Stack:** C# / .NET 10 / WPF, one self-contained single-file x64 executable.
- **Bilingual:** English (US) and Latin American Spanish (es-419), hot-swappable.
- **Defaults:** Spanish UI + dark theme, window starts maximized.
- **Only external prerequisite:** Npcap (or legacy WinPcap). The app itself needs no installer.

## 2. Current state (verified 2026-12-02)

| Item | State |
|---|---|
| Build | `dotnet build src/SelfishNetV2.sln -c Release` → 0 warnings, 0 errors |
| Tests | **130/130 green** in ~16 s (no hardware, no admin); last verified in the 2026-12-02 QC pass |
| Package audit | Clean; no package changes since |
| Field test | An earlier build limited a phone on a real LAN (both engines, live switch, healing); the current x64 build is **not yet field-tested** |
| Adapter switch | `NetworkChange` watcher is unit-tested but has **no live test** |
| Artifacts | Local `SelfishNetV2-x64.exe` (62.7 MB), rebuilt 2026-12-02 from .NET 10 x64 source; git-ignored, not in a clone |
| Build output | Cleaned; `publish/`, `src/**/bin`, `src/**/obj` absent |
| OS support | Windows 10 1607 → 22H2 and all Windows 11 releases; floor declared and guard-tested |
| Elevation | Starts unelevated; offers one elevated restart only if Npcap restricts the driver |
| Repo | Source + docs + guides; reference/prototype removed; x86 exe and worktrees gone; portable exes git-ignored |

## 2b. Completed workstream — hardening (2026-10-28 → 2026-10-29)

- Branch/worktree: `revamp-hardening`, merged into `main` on 2026-10-29; worktree
  removed after integration.
- Audit: `docs/REVAMP_HARDENING_AUDIT.md`.
- Approved plan: `docs/superpowers/plans/2026-10-28-revamp-hardening.md`.
- Sequence: Must-fix tasks 1–2, persistence task 3, discovery/input task 4,
  display/performance task 5, hygiene/docs task 6, final verification task 7.
- Current status: **Tasks 1–7 complete; final-review fix pass applied; merged into
  `main` on 2026-10-29.** Capture
  shutdown is fail-safe (a stuck spoof/sweep is leaked, not closed), fatal receive
  errors stop shaping and heal, catalog clears remove UI rows, saved caps render on
  first load, and an unmatched pcap GUID is rejected. Device memory writes
  atomically with `.bak` recovery; in-session global-MAC replacement resets old
  policy; same-IP inheritance requires randomized MACs and a recent sighting; late
  DNS cannot overwrite a user edit. Discovery is capped, starts at the local
  address, reports completion, and cap entry clamps overflow/sub-unit values.
  Catalog updates fire only on identity changes; the chart shares one scale; a
  named mutex prevents two copies; adapter errors are specific; failed heals keep
  their claim for a close retry; logoff teardown is bounded. Test packages are
  current and vulnerability-free; docs/guides are current. Final verification:
  Release build 0 warnings/0 errors, **127/127 tests green**, package audit clean,
  working tree clean on branch `revamp-hardening`.
- Standing user requests: keep this file's storyline current after every
  milestone; update `GUIDE_EN.txt` / `GUIDE_ES.txt` when behavior changes; never
  commit the root executables (they are git-ignored); `reference/` and
  `prototype/` were removed on 2026-10-29 after the hardening branch was accepted.

## 2c. Completed workstream — .NET 10, x64-only, network recovery (2026-11-13)

- Stack: .NET 10 LTS, WPF, single self-contained x64 exe.
- Network recovery: adapter removal/change is detected from Npcap errors and
  `NetworkChange` events; shaping stops, old LAN rows clear, and the app prompts
  for the new adapter.
- Tests: 127/127 green; .NET 10 build 0 warnings/0 errors.
- Published x64 startup smoke test passed on Windows with Npcap installed (main
  window opened and closed cleanly; no shaping session was started).
- Live LAN and adapter-loss test steps: `docs/LIVE_TEST_PLAN.md` (isolated test
  network only; never disable the primary internet adapter).
- 32-bit Windows is no longer supported.

## 3. How to build, test, publish, clean

```powershell
dotnet build src/SelfishNetV2.sln -c Release      # build everything
dotnet test  src/SelfishNetV2.sln -c Release      # 130 tests, no hardware/admin needed
src\publish.bat                                    # → publish\x64\SelfishNetV2.exe
tools\clean.cmd                                    # reclaim build output (~1 GB after publishing)
```

Verification without UAC (used throughout development): a throwaway console project referencing
`SelfishNetV2.App`, calling `new App().InitializeComponent()`, constructing `MainWindow` and then
`Measure/Arrange/UpdateLayout` + exercising theme/language/unit commands. It catches runtime XAML
and resource errors that a compile cannot. Published exes can also simply be launched (manifest is
`asInvoker`) and closed after a few seconds to prove startup.

## 4. Architecture in brief

```
WPF shell (MVVM, themes, charts)
   │  DTOs / events only — never pcap types
EngineOrchestrator (owns the ACTIVE session, performs swaps)
   │  IEngineSession contract
LegacyEngine        |  ModernEngine
   │                │
Packet I/O: IPcapDriver → WpcapDriver (Npcap → WinPcap) | LoopbackDriver (tests)
```

- **App core owns the `DeviceCatalog`** (devices, caps, names, flags) — it survives engine switches.
- **Two engines, one wire protocol.** Frame bytes come from the shared, parity-tested
  `ArpFrameBuilder`; only policy differs:

| Aspect | Legacy (spec-locked 2007) | Modern (default) |
|---|---|---|
| Spoof burst | 4 frames/victim incl. the inert codegen leftover | 3 functional frames |
| Re-poison | every 5 000 ms | every 2 000 ms + double initial burst |
| Reactive ARP defense | off | on (answers victim→gateway requests, router→victim replies, victim announcements) |
| Cap policy | hard 1-second window (`cap != 0 && cap <= bytesThisSecond`) | token bucket (hi-res clock, 50 ms burst, single-packet deficit, clamp-not-refill) |
| Capture filter | `ip` | `ip or (vlan and ip)` (802.1Q/802.1ad aware) |
| Capture latency | 20 ms timeout | `mintocopy = 1` (wake per packet) |

- **Forwarding** (original-faithful): classification by **source MAC** — own frames counted,
  router-sourced = download (matched by destination IP), otherwise upload (matched by source MAC).
  MACs are rewritten to relay. Numeric keys (`uint` IP / `ulong` MAC), zero allocation per packet,
  one reused 64 KB transmit buffer.
- **Healing** (best-effort by nature): registry `_poisoned` (ip→mac) independent of UI flags;
  35 unicast restore pairs + 3+3 broadcast gratuitous announcements per device; gateway MAC
  re-resolved once per pass; failed claims retried on Close; Windows logoff/shutdown heals
  synchronously with a 3 s bound and skips the quit dialog. Force-kill and devices that reject
  ARP corrections cannot be handled — the user guides say so.
- **Discovery**: passive ARP learning always on + a quiet 60 s background sweep; manual Discover.
- **Elevation**: `asInvoker` + `DriverAccessProbe`; the only thing that can need admin rights is
  the Npcap driver, and that is an install-time option.
- **Missing-driver UX**: without Npcap the app still opens normally, shows a warning banner and a
  **Download Npcap** button that opens `https://npcap.com/#download` (the only prerequisite).
- **Driver discipline**: one capture per handle, `breakloop → join → close`, `pcap_pkthdr` asserted
  at 16 bytes (LLP64), first-frame sanity check, ABI guard test.

## 5. Repository layout

```
SelfishNet v2/
├── AGENTS.md                        # ★ this file: project rules + context
├── README.md                        # human-facing overview, support matrix, hygiene
├── GUIDE_EN.txt / GUIDE_ES.txt      # plain-language user guides (user-maintained, do not rewrite)
├── VISUAL_DESIGN_SYSTEM.md          # user-provided design-system reference
├── SelfishNetV2-x64.exe              # local published x64 copy — git-ignored
├── docs/                            # blueprint, findings, OS support, postmortem, backlog, units, i18n spec
├── src/                             # the revamp
│   ├── SelfishNetV2.Core/           #   DTOs, DeviceCatalog, ArpFrameBuilder, PacketClassifier, TokenBucket
│   ├── SelfishNetV2.Drivers/        #   wpcap FFI, PcapCaptureSession, LoopbackDriver, probes, ABI self-test
│   ├── SelfishNetV2.Engines/        #   IEngineSession, EngineSessionBase, LegacyEngine, ModernEngine
│   ├── SelfishNetV2.Services/       #   Localization, Settings, KnownDevices, EngineOrchestrator, formatter
│   ├── SelfishNetV2.App/            #   WPF shell: Assets/, Themes/, Theming/, Controls/, ViewModels/, Views/
│   ├── SelfishNetV2.Tests/          #   130 tests
│   ├── Directory.Build.targets      #   OS floor + WinRT projection exclusion
│   └── publish.bat                  #   self-contained x64 publish
├── tools/                           # clean.cmd/ps1 + README
└── publish/                         # build output (git-ignored)
```

The icon source `docs/selfishnet icon.png` is local-only (untracked, by owner request);
`src/SelfishNetV2.App/Assets/selfishnet.ico` is the committed build input.

## 6. Decisions log (why things are the way they are)

| Decision | Reason |
|---|---|
| C#/.NET 10/WPF self-contained x64 | .NET 8 is out of support; .NET 10 LTS keeps the P/Invoke/WPF stack current without installers |
| One exe per architecture | A self-contained .NET app embeds an arch-specific runtime; XP→11 in one binary is impossible |
| OS floor declared as 10.0.14393 | .NET 10 minimum; `Directory.Build.targets` (not `.props` — there `$(TargetFramework)` is still empty and the condition silently fails) + a guard test |
| WinRT projection excluded from publish | Raising the target platform dragged a 24 MB unused assembly into every bundle |
| Dual engines | A/B comparison and an instant fallback; Legacy stays a faithful 2007 replica |
| Healing registry | The prototype healed only currently-ticked devices, orphaning caches |
| Reactive poison + 2 s cadence | Fixes the observed "device escaped shaping" race |
| `asInvoker` + access probe | Admin is only needed when Npcap restricts the driver; avoids a UAC prompt otherwise |
| Settings follow rotated MACs | Phones randomize their Wi-Fi MAC; caps/names match by MAC → last IP → hostname so limits follow the device |
| Spoofing is unconditional | Per-device Spoof column removed (user request); every discovered device is shaped. Legacy `Targeted` flags are ignored on load and normalised to true on save |
| 1 Hz live speeds | UI computes per-device rates from lifetime counters once per second, matching the engine's cap/display window |
| Healing is paced and quiet | Restore bursts sleep 4 ms/pair (Realtek/Npcap error 31 under dense sends); heal-path send failures are counted, never shown as dialogs |
| Fail-closed shaping | A gateway-less adapter is rejected (`MsgNoGateway`) and send failures are surfaced — never a silent "running but not spoofing" state |
| Adapter loss: stop and prompt | Watcher + stop + prompt is safer than auto-resume, which could poison an unintended LAN; the app never auto-starts shaping on a new network |
| No old-LAN poison warning in app/guides | The owner said that warning was for them personally, not a product message |
| Portable exes git-ignored, not versioned | Keeps the repository source-only and under GitHub's file limits; build with `src\publish.bat` when needed |
| Spanish + dark defaults, maximized start | User preference |
| Win7/XP deferred | Documented options in `docs/PENDING.md` (net48 and net40 forks) |

## 7. Defect history and prevention

Full catalogue: `docs/REVAMP_BLUEPRINT.md` §1 (C1–C3 critical, H1–H3 performance, M1–M8 behaviour)
and `docs/PROTOTYPE_POSTMORTEM.md` (why the prototype failed: escaping poison, orphaned heal,
teardown races, pcap ABI, hot-path allocations, broadcast fallback, no retry, no engine fallback,
UI blocking, clock/refill).

Rules adopted (keep them):
1. Frame builders are parity-tested against golden byte vectors.
2. Driver-boundary ABIs are asserted in tests and sanity-checked at runtime.
3. Shutdown is always `breakloop → join → close`; cancellation precedes joining.
4. No string identity or steady-state allocation in the packet hot path.
5. Anything that modifies the network needs a registry entry and a heal path.
6. Failure paths are tested on `LoopbackDriver` — no hardware required.
7. Promises stay scoped (healing is best-effort; say so).

## 8. Test map (130 tests)

| File | Guards |
|---|---|
| `ArpFrameBuilderParityTests` | Byte-for-byte ARP frames (request/poison/self-refresh/inert/restore) + parsing |
| `PcapAbiTests`, `CompatibilityTests` | 16-byte LLP64 `pcap_pkthdr`, header sanity, declared Win10 1607 floor |
| `PacketClassifierTests` | Source-MAC flows, VLAN walk, short frames |
| `DeviceCatalogTests` | Dual index, MAC re-indexing, MAC moving to a new IP (no ghost row), sorting, spoof-target filtering |
| `TokenBucketTests` | Unlimited rate, sustained rate, deficit rule, clamp-not-refill |
| `SpeedFormatterTests` | KByte/s ↔ KBit/s conversion and formatting rules |
| `EngineIntegrationTests` | Learning, burst shapes, forwarding/rewriting, blocking, caps, exact 35-pair healing, engine swap, adapter-switch healing, adapter drop clears the session and rows, no-gateway hard fail |
| `EngineRobustnessTests` | Reactive poison, broadcast healing, untarget heal, close retry, 10 000-frame burst, auto-scan, close-after-stop silence |
| `KnownDevicesStoreTests` | Settings follow rotated MACs: exact MAC → last IP → hostname; no override once applied; sighting writes coalesced |
| `DeviceIdentityTests` | Global-MAC replacement resets policy; randomized (local) MAC rotation keeps it |
| `ShutdownHammerTests` | 300 start/stop/dispose cycles; engine open/close under load |
| `CaptureSafetyTests` | Stuck receive thread is leaked, not closed; fatal receive error stops shaping and heals; `ERROR_DEVICE_REMOVED` is classified as `AdapterRemoved` |
| `PersistenceTests` | Atomic save, `.bak` recovery, corrupt-main fallback, one-write bulk update |
| `ViewModelStateTests`, `AdapterMatchTests` | Saved cap rendering, sub-1 display, in-progress cap edit guard, no pcap GUID match |
| `SingleInstanceTests` | A second copy cannot acquire the named mutex |

## 9. Environment and prerequisites

- Windows 10/11 x64 (target machine). .NET SDK 10 required only to build; the exe is standalone.
  `global.json` pins SDK **10.0.403** (`rollForward: latestFeature`); verified on Windows 10.0.26200.
- Npcap (https://npcap.com) preferred, WinPcap fallback; verified at `C:\Windows\System32\Npcap\wpcap.dll`. Npcap's "restrict to administrators"
  install option decides whether elevation is needed.
- `%AppData%\SelfishNetV2\` holds the only persistent data: `settings.json` (language, theme,
  units, last adapter, engine) and `known_devices.json` (names, caps, blocked flag, last IP
  per MAC). No logging, no traffic/payload storage.

## 10. Working timeline (compact story, survives the history rewrite)

1. **Reverse engineering** — original 2007 binary and `PcapNet.dll` dissected; mechanics verified
   (`docs/ORIGINAL_FINDINGS.md` corrects the earlier analysis on five points).
2. **Prototype** — free-model C#/WinForms app in `prototype/`; proved the concept, failed on the
   edge cases (postmortem).
3. **Blueprint** — defect synthesis, stack decision (C#/.NET 8/WPF), dual-engine architecture.
4. **Rebuild** — Core → Drivers → Engines → Services → WPF shell → tests; first clean build and
   portable publish.
5. **Acceptance test on a real LAN** — shaping worked on both engines; a device escaped once →
   reactive defense, 2 s cadence, healing registry, session-end healing.
6. **OS certification** — declared Win10 1607 floor + guard test, DWM 1809 fallback, dual-arch
   publish (x64 + x86), WinRT projection excluded, support matrix documented.
7. **Repository hygiene** — history rewritten to purge ~200 MB of binaries; build output ignored;
   `tools/clean.cmd` added (~1.1 GB reclaimed locally).
8. **Clone-and-run (later reverted)** — the two portable exes (x64/x86) were once re-added to
   the repository root as versioned deliverables; they were removed from tracking on 2026-10-29
   and are now git-ignored local artifacts. ARM support was dropped. The app shows a
   "Download Npcap" button when the only prerequisite is missing.
9. **Field report "it stopped working"** — live diagnosis showed the app still spoofs and counts
   correctly; the real cause was a phone rotating its Wi-Fi MAC, so the saved cap stayed on the old
   MAC entry and the new entry was unlimited. Fixed with identity fallback (MAC → last IP →
   hostname), plus fail-closed shaping (no gateway), send-failure reporting and About diagnostics.
10. **UX round** — Spoof column removed (all devices shaped by default), Reset-limits button,
    numeric-only limit boxes (empty = 0), taller rows, 1 Hz live speeds (reverted from
    4 Hz on 2026-10-29), paced/silent healing.
11. **UI cleanup** — OS-forwarding detection/column/warning removed entirely (user request),
    adapter dialog rows sized for two-line text and given the dark title bar, and the numeric
    editor now inherits the themed TextBox style instead of rendering white (implicit WPF styles
    do not apply to derived controls).
12. **About redesign** — the MessageBox was replaced by a proper `AboutWindow`: organized
    System/Traffic-control sections, larger Medium typography, live diagnostics, a **read-only**
    OS-forwarding row (IPEnableRouter) with a short explanatory hint, and a "Copy details" button.
    The OS-forwarding check exists only for this display — nothing warns or blocks on it.
13. **Hardening workstream (2026-10-28, complete pending integration)** — a full audit
    found shutdown timeout hazards, a fatal-capture-error path that left victims
    disconnected, stale UI state after adapter switches, saved caps not shown, unsafe
    IP-reuse inheritance, non-atomic settings writes, and unbounded discovery. The
    approved plan is `docs/superpowers/plans/2026-10-28-revamp-hardening.md`; Tasks
    1–6 and the fresh-review fix pass are complete. The review added: stuck spoof
    threads and discovery sweeps are leaked/stopped instead of closing a live handle,
    in-session global-MAC replacement resets old policy, failed heals retain their
    claim, logoff teardown is bounded, discovery starts at the local /24, and adapter
    selection surfaces a specific no-Npcap message. Full suite: **124/124**; test
    packages have no known vulnerabilities. The root executables were intentionally
    not rebuilt or committed during hardening; update them only after a stable
    release check.
14. **Repository cleanup (2026-10-29)** — the hardening branch was merged into `main`; the
    two root executables were untracked and added to `.gitignore`, then rebuilt from the
    current code and smoke-started (x64/x86); `reference/` and `prototype/` were removed;
    the table refresh was returned to 1 Hz; current docs and guides were updated. The
    worktree was removed after integration.
15. **History reset and build-output cleanup (2026-11-01)** — all prior Git history was
    replaced with a single current-state commit to remove old large blobs; `publish/` and
    every `src/**/bin` / `src/**/obj` were deleted as reproducible output. The rebuilt root
    executables were kept locally and remain git-ignored. No source behavior changed.
16. **.NET 10, x64-only, network recovery (2026-11-13)** — migrated all projects to
    .NET 10 LTS and a single x64 publish; added adapter-removal detection and a
    `NetworkChange` watcher that stops shaping, drops the old LAN rows, and prompts for
    the new adapter. Tests: 127/127.
17. **Icon + QC pass (2026-12-02)** — added the multi-size app/exe icon from the badge
    (simplified 16–24 px variant for legibility); a known MAC that moves to a new IP now
    replaces its old row instead of leaving a ghost; adapter recovery cannot open a picker
    mid-teardown and a failed open always clears Busy; discovery sightings coalesce their
    disk writes; the driver access probe tries every device; guides no longer mention the
    removed per-device spoof switch. Tests: **130/130**.

## 11. Backlog (see `docs/PENDING.md`)

- **Next:** live LAN shaping and adapter-loss field tests (`docs/LIVE_TEST_PLAN.md`, isolated network only).
- **P1** Windows 7 SP1 support: separate `net48` build (medium–large port).
- **P2** Windows XP SP3 support: separate `net40` fork (large; the preserved 2007 build covers XP today).
- **P3** Mesh/multi-MAC routers (blueprint M4), configurable auto-scan interval, optional installer,
  chart export, code signing.
