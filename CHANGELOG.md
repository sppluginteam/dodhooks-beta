# Changelog

All notable changes to DODHooks are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.6.0/),
and this project follows SourceMod-style versioning where the extension is
built against SourceMod 1.12.

## [1.6.7] - 2026-12-17

### Changed
- **Gamedata refreshed for the 2026-12-15 DoD:S server update** (`server.dll`
  PE timestamps `0x6B219D25` x86 / `0x6B219DF4` x64):
  - **x86 signatures updated (3)**: `VoiceCommand` (stack frame is now `0xB4`,
    `push edi` prologue), `AddWaveTime` (fixed `[ebp+8]` operand,
    `sub esp,0x10`) and `DODRespawn` (fixed member offsets `0x10C` / `0x14FC`).
  - **`windows64` signatures updated (3)**: `CreateStandardEntities` (RIP
    displacements moved; pattern lengthened to 39 bytes and fully wildcarded),
    `PopHelmet` and `RoundState` (call displacements wildcarded).
  - **Unchanged**: 7 x86 and 7 x64 signatures, plus both
    `g_pObjectiveResource` offsets (`windows` `67` -> `0x104F223C`,
    `windows64` `75` -> `0x1806BE580`).
  - All 20 `windows` / `windows64` patterns match **exactly once** in the new
    binaries; every x64 hit starts a `.pdata` `RUNTIME_FUNCTION`.
- `linux` / `linux64` entries are untouched - no Linux server binaries were
  part of this update, so the `@` symbol lookups stay as they were.
- `TROUBLESHOOTING.md` / `TROUBLESHOOTING_zh.md`: validation notes updated to
  the 2026-12-15 binaries.

### Compatibility
- These signatures target the 2026-12-15 build. On a server that has not been
  updated yet (2026-09-16 build) the three refreshed x86 signatures no longer
  match: the extension still loads and reports `6/9` detours. Ship the 1.6.6
  `dodhooks.txt` if you still have to support the older binary.

## [1.6.6] - 2026-11-23

### Fixed
- **PopHelmet x64 detour crash**: the x64 MS ABI passes the two 12-byte Vector
  args by hidden pointer; the by-value `DETOUR_DECL_MEMBER2` signature forwarded
  garbage to the original function (`movsd [rsi]` access violation). The x64
  build now skips the original call (the forward still fires) — a safe
  degradation for a visual-only effect. Verified: 9/9 detours, no AV, test
  plugin diagnostic passes on srcds_win64.exe.

## [1.6.5] - 2026-11-23

### Fixed
- **PopHelmet windows64 signature**: located via the CDODPlayer member
  accessor (`lea rcx,[rdi+0x14d0]` + call) and the Vector `addss` sequence
  plus a GetPlayerClass call. The extension now installs **all 9 detours on
  both 32-bit and 64-bit** servers.

### Changed
- Release archives now ship the test plugin **source** (`dodhooks_test.sp`)
  under `addons/sourcemod/scripting/` - no compiled `.smx` included; compile
  it yourself with `spcomp` if needed.

## [1.6.4] - 2026-11-23

### Added
- **Full 64-bit (x64) support**: working `windows64` gamedata signatures for
  `CreateStandardEntities`, `VoiceCommand`, `JoinClass`, `SetWinningTeam`.
  The extension now installs 8 of 9 detours on `srcds_win64.exe`; `PopHelmet`
  has no unique x64 byte pattern and is skipped with a non-fatal warning.
- **Zero-byte `dodhooks.autoload` marker** shipped at `extensions/` root, so
  SourceMod auto-loads DODHooks on both x86 and x64 servers without any plugin
  `#include` or manual `sm exts load`.
- `BUILD_zh.md`: Chinese build documentation (English `BUILD.md` split out).

### Fixed
- `CreateStandardEntities` windows64 signature was truncated (missing the 4th
  byte of the RIP-relative displacement); now matches uniquely.
- `g_pObjectiveResource` x64 comment address corrected to `0x1806B9210`.
- Stale README warning about "must manually load the extension" removed.
- Test plugin enum sanity check no longer emits compiler warnings; detour
  count is now dynamic (was hardcoded 9/9).
- CI release now triggers only on `v*` version tags instead of every push.

## [1.6.3] - 2026-09-24

### Verified (no change required)

- **Gamedata re-validated byte-for-byte against the current server binary**
  (`server.dll`, PE timestamp `0x6AAA1368`, 2026-09-16):
  - All 9 Windows x86 signatures match **exactly once** each — no ambiguity,
    no drift. `CreateStandardEntities`, `VoiceCommand`, `JoinClass`,
    `PopHelmet`, `SetWinningTeam`, `DODRespawn`, `AddWaveTime`, `RoundState`,
    `PlayerState`, `BombTargetState` are all correct.
  - The `g_pObjectiveResource` offset `67` was disassembled and confirmed: it
    lands on the 4-byte operand of the `mov [g_pObjectiveResource], eax`
    instruction belonging to the `dod_objective_resource` creation block
    inside `CreateStandardEntities`. (Offset 40 is `g_pPlayerManager` —
    do NOT "fix" 67 to 40.)
  - Conclusion: **signatures and offsets did not need updating.**

### Fixed

- **Critical: a single missing detour no longer aborts the whole extension.**
  `SetupDetours()` used to `return false` (failing `SDK_OnLoad`, i.e. the
  extension never appears in `sm exts list`) if *any one* of the 9 signatures
  failed to resolve. Failures are now non-fatal: the extension loads, prints
  `DODHooks: loaded - N/9 detours active`, and names every inactive detour.
- **Critical: round state changes were being swallowed.** `RoundState` kept a
  `static iPreviousRoundState` cache and, on a repeated value, returned
  *without* calling the original `CDODGameRules::State_Enter()`. That silently
  dropped legal transitions (and only updated the cache when a plugin returned
  `Plugin_Handled`), which can stall the round. The cache is gone; every state
  change now reaches the original code unless a plugin blocks it.
- **Critical: forward registration/teardown ordering.**
  - Forwards are now created in `SDK_OnLoad` **before** any detour is enabled
    (a detour callback dereferences its forward pointer, so enabling a detour
    before the forward exists is a null-deref waiting to happen).
  - `SDK_OnUnload` now tears down detours **before** releasing forwards
    (previously it released forwards first while detours were still live).
- **`SDK_OnAllLoaded` no longer aborts when bintools is unavailable.** It used
  to `return` early, which skipped offset resolution *and*
  `InitializeValveGlobals()`. A missing bintools now only disables the
  call-based natives.
- **Unresolved send-properties no longer corrupt memory.** `GetSendPropOffset`
  returned `-1` (0xFFFFFFFF) and natives happily wrote through it. It now
  returns `INVALID_SEND_PROP_OFFSET`, every native validates the offset first
  and returns a clean plugin error, and unresolved groups are reported in the
  console at load time.
- **`DOD_SetNumControlPoints` had no range check** and would write any value
  into the objective resource. Now validated against `0..MAX_CONTROL_POINTS`.
- **`DODPlayerClass` off-by-one in `dodhooks.inc`.** The include declared
  `DODClass_None = 0, DODClass_Rifleman = 1 ... DODClass_Rocket = 6`, but the
  game (and `extension.h`) use `None = -1, Rifleman = 0 ... Rocket = 5`
  (verified: `HandleCommand_JoinClass` tests the incoming class against `-2`
  for random). Every class was shifted by one. The include now matches the
  game, and both sides carry a comment warning against regressing it.

### Changed

- **Corrected: `bin/x64/server.dll` IS a real DoD:S server binary.** A previous
  note claimed DoD:S has no 64-bit server. That was wrong — the x64 DLL exports
  the same 8 symbols as the x86 one (`CDODBombDispenser`, `CAreaCapture`,
  `CWeaponDODBase`, `CreateInterface`, `cvar`), just with x64 calling
  conventions, and contains the same server-side strings
  (`dod_objective_resource`, `DODRoundState: entering`, `BOMB_TARGET_ACTIVE`).
  It is a complete, usable 64-bit server binary.
- **`windows64` signatures are now shipped** as a forward-looking measure, so
  the extension keeps working if/when Valve enables the 64-bit DoD:S server.
  Resolved and shipped: `CreateStandardEntities`, `DODRespawn`, `AddWaveTime`,
  `RoundState`, `PlayerState`, `BombTargetState`.
  `VoiceCommand`, `JoinClass`, `PopHelmet`, `SetWinningTeam` have multiple
  near-identical x64 candidates and could not be uniquely resolved — they are
  deliberately left out rather than risk hooking the wrong function.
- **`g_pObjectiveResource` resolution rewritten for x64.** x86 stores an
  absolute address (`mov [abs32], eax`), but x64 uses RIP-relative addressing
  (`mov [rip+disp32], rax`), so the 4 bytes at the offset are a *displacement*,
  not a pointer. The x64 offset now points at the displacement field and
  `vglobals.cpp` computes `target = pAddress + offset + 4 + disp32`.
  (`windows64` offset 75 = second store = objective resource; the first store,
  offset 39, is `g_pPlayerManager`.)

### Added

- **`linux64` keys** in `dodhooks.txt`. 64-bit Linux servers look up the
  `linux64` key first; without it the symbol lookups fail silently.
- **Diagnostic natives**: `DOD_IsAvailable()`, `DOD_GetDetourCount()`,
  `DOD_GetDetourTotal()`, `DOD_IsObjectiveResourceReady()`.
- **`dodhooks_test.sp` diagnostics**: `dodhooks_test` now prints detour
  health (`Detours active: 9/9`), objective-resource readiness, and a class
  enum sanity check, and tells you what each failure pattern means.
  `dodhooks_status` reports every forward's fire count and warns when detours
  are installed but nothing has fired.

## [1.6.1] - 2026-08-24

### Fixed

- **Critical: Extension auto-load was broken.** The `dodhooks.inc` header
  declared `file = "dodhooks.ext.2.dods"` in the `public Extension` block,
  but SourceMod's auto-loader expects the **base name** `file = "dodhooks.ext"`
  and appends the game suffix (`.2.dods`) and platform extension (`.so`/`.dll`)
  automatically. The over-specified filename caused resolution to fail, so the
  extension would not auto-load and required manual `sm exts load dodhooks`.
  Fixed by reverting to `file = "dodhooks.ext"` — matching the 2015 psychonic
  original and all standard SourceMod extensions (sdkhooks, dhooks, etc.).

### Added

- `__ext_dodhooks_SetNTVOptional()` — marks all 19 natives as optional when
  `REQUIRE_EXTENSIONS` is not defined, so plugins load gracefully even if the
  extension is unavailable (natives throw a runtime error when called instead
  of blocking plugin load). Restored from the 2015 psychonic include.
- Conditional `autoload` / `required` via `AUTOLOAD_EXTENSIONS` and
  `REQUIRE_EXTENSIONS` defines, allowing plugin authors to control extension
  loading behavior at compile time. Restored from the 2015 psychonic include.
- Enumerations restored from the 2015 psychonic include:
  - `DODRoundState` — round states (RoundInit, PreGame, StartGame, PreRound,
    RoundRunning, AlliesWin, AxisWin, Restart, GameOver)
  - `DODPlayerState` — player states (Active, Welcome, PickingTeam,
    PickingClass, DeathAnim, ObserverMode)
  - `DODBombTargetState` — bomb target states (Inactive, Active, Armed)
  - `DODVoiceCommand` — all 39 voice command IDs (Attack, Hold, Move, Medic,
    Grenade, Sniper, etc.)
- `#define MAX_CONTROL_POINTS 8` constant.
- `stock bool IsPlayerClassValid(DODPlayerClass playerClass)` utility function.

### Changed

- `DOD_SetRoundState`, `DOD_SetPlayerState`, and `DOD_SetBombTargetState`
  now use strongly-typed enum parameters (`DODRoundState`, `DODPlayerState`,
  `DODBombTargetState`) instead of raw `int`, providing compile-time type
  checking for plugin authors.

## [1.6.0] - 2026-08-23

### Added

- Auto-load via the SourcePawn include: `dodhooks.inc` now declares
  `public Extension __ext_dodhooks`, so any plugin that
  `#include <dodhooks>` makes SourceMod automatically load `dodhooks.ext`
  (`dodhooks.ext.2.dods`) at runtime. No `.autoload` marker file or manual
  `sm exts load` is required.
- Single-command builds for both architectures:
  - `build.bat` (Windows) builds x86 + x64 and produces
    `DODHooks-<ver>-sm1.12-windows.zip`.
  - `build.sh` (Linux) builds x86 + x64 and produces
    `DODHooks-<ver>-sm1.12-linux.tar.gz`.
  - `build_linux_docker.sh` runs the Linux build inside the official
    AlliedModders build container.
- Release packaging:
  - 32-bit binary in `extensions/` (default).
  - 64-bit binary in `extensions/x64/` subfolder.
  - GameData copied from repository `gamedata/dodhooks.txt`.
  - `dodhooks.inc` packaged into `scripting/include/`.
- GitHub Actions workflow that builds Windows (x86+x64) and Linux (x86+x64)
  and publishes three release archives on tags:
  - `DODHooks-<tag>-sm1.12-windows.zip`
  - `DODHooks-<tag>-sm1.12-linux.zip`
  - `DODHooks-<tag>-source.zip`
- Bilingual documentation (`README.md` / `README_zh.md`) and this changelog.

### Fixed

- Correct `configure.py` flags: `--arch=x86|x64` (was `--target`) and
  `--sdks=dods` (was `dod`) across all build scripts, `Dockerfile` and CI.
- `PackageScript` now copies GameData from the repository's
  `gamedata/dodhooks.txt` and the include from
  `sourcemod/scripting/include/dodhooks.inc` (previously referenced the wrong
  paths).
- Unified dependency versions: build scripts, CI, and setup script now all use
  Metamod:Source `1.12-dev` branch (previously Windows builds used `1.11-dev`).

### Changed

- Consolidated build scripts; removed the broken Windows→Linux cross-compile
  attempt and redundant `docker/`, `scripts/`, `build_linux.sh` files.
- GameData default section documented as targeting Day of Defeat: Source
  (game folder `dod`).

### Compatibility

- SourceMod 1.12 / 1.13
- Metamod:Source 1.12 / 2.0
- Windows and Linux, 32-bit and 64-bit
