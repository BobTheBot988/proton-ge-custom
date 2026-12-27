Kronos / Black Ops 7 BO7 offline-client Wine patches
===================================================

Applied by patches/protonprep-valve-staging.sh after all existing GE,
Wine-Staging, game and pending hotfix patches, immediately before the
final autoreconf/make_requests step.

Patch order
-----------

0001-ntoskrnl-driver-hosting.patch
    r6 ntoskrnl driver-hosting and Steam-like process/file support:
    - synthetic PsLoadedModuleList with add_loaded_module/find_ldr_module
    - native/.sys/hal.dll/ci.dll loader-notification tracking and cleanup
    - file create security/access-state setup and FILE_OBJECT flags
    - synthetic process/thread notification registration and dispatch
    - KeGetProcessorIndexFromNumber / KeGetProcessorNumberFromIndex
    - KeSetSystemGroupAffinityThread / KeRevertToUserGroupAffinityThread
    - MmCopyMemory (virtual copy, replacing the GE ACE stub)
    - IoRegisterBootDriverCallback / IoUnregisterBootDriverCallback stubs
    - PsSetCreateProcessNotifyRoutineEx2 / PsSetCreateThreadNotifyRoutineEx
    - PsLoadedModuleList data export and related ntoskrnl.exe.spec exports

0002-ntoskrnl-randgrid-workarounds.patch
    Exact-build-gated Randgrid.sys workarounds:
    - lumen_randgrid_sat timestamp 0x67db19ac / SizeOfImage 0x5c2000 gate
    - C:\bo7-poke.on-gated Randgrid process-table pointer write in create
    - Randgrid unload clearing of base/end globals
    - vectored_handler execute-AV-at-NULL workaround returning 1

0003-ntdll-dispatcher-shape-and-sysinfo.patch
    - KiUserExceptionDispatcher call at offset +0x29 with 4-byte NOP padding
      and adjacent 12-byte dispatch_exception_stub (40 55 56 57 5f 5e 5d e9)
    - NtQuerySystemInformation classes 145 (SystemSecureBootInformation) and
      165 (SystemIsolatedUserModeInformation), returning zeroed data

0004 (win32u HAGS override) was dropped; GE's own HAGS handling is used again.

0005-ci-dll.patch
    - Adds dlls/ci (native-subsystem PE stub) and WINE_CONFIG_MAKEFILE(dlls/ci).
    - Exports CiFreePolicyInfo @3 (no-op) and CiValidateFileObject @8
      (returns STATUS_SUCCESS), matching the stub imported by Randgrid.sys.

0006-bcrypt-p224.patch
    - Adds NIST P-224 curve support to Wine 11.0's GnuTLS bcrypt backend:
      curve name property, generic ECC public/private blob magics and
      import/export, ECDSA/SHA-224 signature sizing, and P-224 ECDH curve
      mapping. Curve-specific P-256/P-384/P-521 blobs retain their magic;
      generic provider blobs now use the Windows generic magic values.

0007 is reserved for another patch and is intentionally absent.

0008-winhttp-accept-enable-http-protocol-on-session.patch
    - Unmodified logic from upstream Wine commit 8fec74dd9e63 by Hans
      Leidekker (17 March 2026), backported into Valve Wine 11.0's
      session_set_option(): WinHttpSetOption(WINHTTP_OPTION_ENABLE_HTTP_PROTOCOL)
      now succeeds on session handles.
    - Without it cod25-cod.exe crashed with error 0x00001338 before loading
      any graphics (seen on this branch at 7f8eaa58, gone with this patch).
    - Fixes that crash only; it does not claim that online play or the whole
      game works.

Runtime notes
-------------

- `proton` sets up the launch automatically when `KronosLauncher.exe`,
  `cod25-cod.exe` or `codcrashhandler.exe` is on its command line. Other games
  are not affected. It:
  - adds the DLL override `xinput9_1_0=n,b`, so the Kronos `XINPUT9_1_0.dll`
    in the game folder is loaded instead of Wine's builtin. It is left alone
    when your `WINEDLLOVERRIDES` already names `xinput9_1_0`;
  - sets `WINE_DISABLE_HARDWARE_SCHEDULING=1`, unless you already set that
    variable or `WINE_ENABLE_HARDWARE_SCHEDULING`;
  - creates `C:\bo7-poke.on`, which enables the Randgrid process-table
    workaround;
  - sets `HKCU\Software\Kronos\Launcher\GameDir` from `KRONOS_GAME_DIR`, or
    from a `cod25` folder next to `KronosLauncher.exe`, when the current value
    does not contain that path, e.g. launch option
    `KRONOS_GAME_DIR="/media/games/BO7-Kronos/Kronos Depot Downloader/cod25" %command%`.
- `WINEHAGS` is no longer read. GE reports hardware scheduling as enabled on
  the NVIDIA proprietary driver unless `WINE_DISABLE_HARDWARE_SCHEDULING` is
  set; on other drivers only with `WINE_ENABLE_HARDWARE_SCHEDULING=1`.
- For standalone Wine none of this is automatic; set the override and
  environment yourself and create the marker with
  `touch "$WINEPREFIX/drive_c/bo7-poke.on"`.
- Existing prefixes need `wineboot -u` after switching to this Wine build so
  the new builtin ci.dll is copied into system32; fresh prefixes get it
  automatically. Do not set a `ci=native` override unless using the standalone
  ci.dll stub instead of the builtin.
- Randgrid.sys must match timestamp 0x67db19ac and SizeOfImage 0x5c2000.
  Other builds log "unknown Randgrid.sys build" and disable the workarounds.
- No native bcrypt override is needed. ci.dll builds as a Wine builtin;
  prefixes using a native ci override need the standalone ci stub instead.
- P-224 ECDSA/key operations depend on GnuTLS SECP224R1/SHA-224 support in
  the bcrypt backend. ECDH secret derivation still depends on a gcrypt-enabled
  Wine build, like the other ECC curves in Wine 11.0.
