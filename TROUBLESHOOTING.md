# DODHooks Troubleshooting

> 中文版：[TROUBLESHOOTING_zh.md](TROUBLESHOOTING_zh.md)
>
> Project: <https://github.com/sppluginteam/dodhooks-beta>

## 0. 32-bit or 64-bit? Let's settle this first

**`bin/x64/server.dll` IS a real DoD:S server binary, not a leftover client DLL.**

Proof — it exports exactly the same 8 symbols as the x86 `bin/server.dll`,
just with x64 calling conventions:

```
x86: ?Touch@CDODBombDispenser@@UAEXPAVCBaseEntity@@@Z
x64: ?Touch@CDODBombDispenser@@UEAAXPEAVCBaseEntity@@@Z
     ?Smack@CWeaponDODBase@@QEAAXXZ
     ?AreaTouch@CAreaCapture@@AEAAXPEAVCBaseEntity@@@Z
     CreateInterface / cvar
```

`CDODBombDispenser`, `CAreaCapture` and `CWeaponDODBase` are all DoD:S
server-only classes. The x64 DLL also contains server-side strings such as
`dod_objective_resource`, `DODRoundState: entering`, `BOMB_TARGET_ACTIVE` and
`Player sent bad joinclass syntax`. It is a **complete, usable 64-bit server
binary**.

### Architecture support (updated)

DODHooks fully supports **both** the 32-bit (`srcds.exe`) and 64-bit
(`srcds_win64.exe`) servers:

- 32-bit: extension loads from `extensions/dodhooks.ext.2.dods.dll`,
  all 9 detours install (`windows` signatures).
- 64-bit: extension loads from `extensions/x64/dodhooks.ext.2.dods.dll`,
  **all 9 detours install** (`windows64` signatures). `g_pObjectiveResource`
  is resolved via RIP-relative addressing on x64 and works correctly.

The single `dodhooks.autoload` marker at `extensions/` covers both
architectures. Make sure the matching Metamod build is loaded
(`addons/metamod/bin/server` for x86, `.../bin/win64/server` for x64).

### `g_pObjectiveResource` resolution differs on x64

This is an easy trap. On x86 the instruction stores an absolute address, so a
plain offset dereference works:

```
x86: A3 xx xx xx xx              mov [abs32], eax
```

On x64 the code uses RIP-relative addressing, so those 4 bytes are a
**relative displacement**, not a pointer:

```
x64: 48 89 05 ?? ?? ?? ??        mov [rip+disp32], rax
```

The x64 offset therefore points at the displacement field and the extension
computes:

```
target = pAddress + offset + 4 + disp32
```

In `dodhooks.txt`, `windows64` offset `75` is the displacement field of the
**second** store — the one saving the freshly created `dod_objective_resource`.
(The first store, offset `39`, is `g_pPlayerManager`.)

### Confidence level of the `windows64` signatures

Since 1.6.7 **all nine** `windows64` signatures are uniquely resolved and
shipped. They were derived by byte-verifying each pattern against the
validated x64 `server.dll` (PE timestamp `0x6B219DF4`, 2026-12-15), using
unique string anchors and instruction sequences:

- `CreateStandardEntities` — the `lea r8/rdx/rcx,[rip+disp]` string-loading
  prologue plus the two `mov [rip+disp], rax` stores
- `VoiceCommand` — the `Voice.%s_%s` format string xref
- `JoinClass` — `#game_class_limit` / `player_changeclass` string xrefs
- `PopHelmet` — CDODPlayer member accessor (`lea rcx,[rdi+0x14d0]`) plus the
  Vector `addss` sequence and a GetPlayerClass call
- `SetWinningTeam` — the `dod_round_win` / `dod_point_captured` string xrefs
- `DODRespawn`, `AddWaveTime`, `RoundState`, `PlayerState`, `BombTargetState`
  — unique prologue byte patterns

All nine match exactly once in the validated binary and every x64 hit starts
a `.pdata` `RUNTIME_FUNCTION`. If your `server.dll` differs (game update),
some may stop matching — the console will name them.

## 1. Extension fails to load / missing from `sm exts list`

Check in this order:

1. **`meta list`** — without Metamod:Source nothing else matters.
2. **File name** — must be
   `addons/sourcemod/extensions/dodhooks.ext.2.dods.dll`
   (`.so` on Linux; 64-bit Linux goes under `extensions/x64/`).
3. **`dodhooks.txt`** must be in `addons/sourcemod/gamedata/`.
4. **`sm exts load dodhooks`** — load manually and read the exact console error.
5. Check the newest error log in `addons/sourcemod/logs/`.

Since 1.6.3, **a single failing signature no longer aborts the whole
extension** — it loads anyway and prints:

```
DODHooks: loaded - 9/9 detours active
```

or

```
DODHooks: loaded - 7/9 detours active
DODHooks: 2 detour(s) inactive - check addons/sourcemod/gamedata/dodhooks.txt
DODHooks: Warning - detour "PopHelmet" not available (...)
```

**The `N/9` number is your fastest diagnostic:**

| Value | Meaning |
|---|---|
| `9/9` | All hooks installed (normal on 32-bit) — the problem is elsewhere (plugin / game logic). |
| `9/9` | All hooks installed on both 32-bit and 64-bit — the problem is elsewhere. |
| `0/9` | Gamedata loaded but nothing matched — `server.dll` version mismatch (game updated, or wrong binary). |
| in between | Individual signatures broke — fix the keys named in the console. |

> Since 1.6.7 all 9 detours are active on both architectures, validated
> against the 2026-12-15 binaries. If you still see fewer, your server.dll
> build differs from the validated one — check the PE timestamp.

## 2. Extension loaded, but the plugin does nothing

Run `dodhooks_test`:

- `Detours active: 9/9` with all `Forward Fire Counts` at 0
  → hooks are installed but never triggered. Make sure you actually performed
  the triggering action (change class, use a voice command, respawn).
- `ObjectiveResource ready: NO` **after a map has loaded**
  → the `CreateStandardEntities` signature or the `g_pObjectiveResource`
  offset is broken; every control-point native will report
  "ObjectiveResource not available".

## 3. Player classes are off by one (Rifleman reported as Assault, etc.)

1.6.3 fixed an off-by-one in the `dodhooks.inc` class enum. Correct values:

**Random = -2, None = -1, Rifleman = 0, Assault = 1, Support = 2,
Sniper = 3, Machinegunner = 4, Rocket = 5**

`dodhooks_test` runs an enum self-check and prints
`!! Class enum is off by one` if the values are wrong.

## 4. Does the gamedata need updating?

**No — 1.6.7 already ships gamedata validated against the 2026-12-15
`server.dll` (PE timestamps `0x6B219D25` x86 / `0x6B219DF4` x64).** Verified
byte-for-byte:

- All 20 `windows` / `windows64` signatures match **exactly once**.
- `windows` offset 67 lands on the 4-byte operand of
  `mov [g_pObjectiveResource], eax` inside `CreateStandardEntities`
  (target `0x104F223C`).
- `windows64` offset 75 is the displacement field of the second
  `mov [rip+disp], rax` (target `0x1806BE580`).

Note that offset 40 is `g_pPlayerManager` — **do not** "fix" 67 to 40.

If your server still runs the 2026-09-16 build, the three refreshed x86
signatures (`VoiceCommand`, `AddWaveTime`, `DODRespawn`) no longer match and
the extension reports `6/9` detours — keep the 1.6.6 `dodhooks.txt` in that
case.

When Valve ships another server update, `dodhooks_test`'s
`Detours active: N/9` tells you immediately which signature broke.
