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

0004-win32u-WDDM_2_7_CAPS-HAGS.patch
    - Overrides KMTQAITYPE_WDDM_2_7_CAPS (type 70) query behavior:
      WINEHAGS unset/empty/leading '0' -> STATUS_NOT_IMPLEMENTED;
      WINEHAGS nonzero -> STATUS_SUCCESS with caps 0x7 (HwSchSupported,
      HwSchEnabled, HwSchEnabledByDefault).
    - Replaces Wine 11.0/GE's existing type-70 handler with the r6 gate;
      the raw r6 patch would duplicate the case label.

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

- Proton automatically defaults `WINEHAGS=1` and creates
  `C:\bo7-poke.on` when launching `KronosLauncher.exe`, `cod25-cod.exe` or
  `codcrashhandler.exe`; `WINEHAGS=0` still disables HAGS reporting. For
  standalone Wine, run with `WINEHAGS=1` yourself (e.g. Steam launch option
  `WINEHAGS=1 %command%`) and create the marker with
  `touch "$WINEPREFIX/drive_c/bo7-poke.on"`.
- Proton also populates `HKCU\Software\Kronos\Launcher\GameDir` when
  `KRONOS_GAME_DIR` points at a `cod25` directory (or when `cod25` sits next
  to `KronosLauncher.exe`), e.g. launch option
  `KRONOS_GAME_DIR="/media/games/BO7-Kronos/Kronos Depot Downloader/cod25" %command%`.
- The registry value HwSchMode=2 is an independent NVIDIA/Streamline
  compatibility hint and does not replace the WineHAGS query.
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
