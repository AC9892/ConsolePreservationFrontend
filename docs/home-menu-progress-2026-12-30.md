# Nintendo Switch HOME Menu execution research

Updated 2026-12-30. Experimental native Ryubing integration.

The objective is execution of the original qlaunch HOME Menu through Horizon high-level emulation. User-supplied firmware 22.1.0 is installed in an isolated local profile. A working HOME Menu screen has not yet been verified. This report is a development status record, not a runnable release.

## Current measured progress

The actual qlaunch executable passes the implemented system-applet proxy factories, an explicitly experimental common-command-350 compatibility response, thread-local handle initialization, HID system policy request decoding, and common-state commands 610/611. It creates display layers and initializes the audio renderer. These milestones do not establish complete service behavior or a working interface.

The latest tested changes add SystemSettingsServer GetQuestFlag (47) and SetQuestFlag (48) with shared runtime state. The final guest run passed the getter and then stopped on missing SystemSettingsServer command 126, GetAppletLaunchFlags. Its paired setter is 127; supported bits and startup behavior still need investigation. The earlier sleep-lock and NFC request-decoding fixes remain in place.

## Sleep-lock implementation

The previous acquisition handler returned success while leaving its completion event unsignalled. Libnx requests acquisition and then waits on the exported event indefinitely. The new implementation records the grant and signals the shared process-owned event.

- Commands 10 and 13 acquire and export a copied readable event handle.
- Command 11 releases the grant and clears availability.
- Command 12 clears the prior grant and immediately reacquires under the current emulator policy.
- Reopening an interface shares the process's event and held state.
- Process exit retires the state; old interfaces cannot rearm it, and a reused process ID receives a new event.
- Kernel synchronization surrounds state changes and event export so scheduling occurs after the transition.

Immediate grant/reacquisition is an explicit HLE policy. Full Horizon sleep/wake, host power coordination and application suspension are not implemented by this change. Runtime validation observed a signalled exported event followed by subsequent guest initialization, removing the previous startup stall.

## NFC initialization correction

Libnx sends an authenticated process-ID descriptor, two raw 64-bit fields (applet resource user ID and PID placeholder), and an input map-alias buffer containing MCU-version records. The NFC and Mifare handlers omitted the process-ID annotation, incorrectly expecting an additional raw integer. The NFP user/system/debug handlers already had the annotation.

The missing annotations were added to NFC and Mifare. The final real guest run executed NFC System initialization without its previous descriptor/payload rejection. This establishes request-decoding progress, not working NFC hardware or tag behavior; existing service stubs remain.

## Quest flag implementation

Libnx defines commands 47/48 as a boolean getter/setter pair. The existing public set-service getter (command 8) always returned false, and no Quest field or persistent Quest settings store existed in this fork. The new handlers use the emulated system's existing SystemStateMgr, which already owns runtime theme and nickname state. Both service getters now read the same thread-safe flag, and the setter updates it across reopened service sessions.

The previous false emulation default is preserved. It is an explicit emulator policy, not a value verified from the original console's saved settings. The flag is isolated between emulated system instances and currently resets when a new SystemStateMgr is created; restart persistence and original settings-save import are not implemented.

## Validation

- All 80 compiled regression checks passed locally.
- The final native Debug build completed with zero warnings and zero errors.
- Sleep-lock tests cover availability, repeated acquisition, release, transient reacquisition, shared events, interface closure, process retirement, process-ID reuse, isolation, synchronization ordering and contention.
- NFC tests inspect the generated request processors across six interfaces, accept the observed PID/buffer shape and continue rejecting missing PID descriptors or truncated input.
- Five Quest tests cover the paired boolean ABI/generated registrations, true/false round trips through both services, reopened sessions, isolated system instances/reset policy and concurrent access.
- In the latest trace, qlaunch queried the Quest flag as false at 10.347 seconds and stopped on missing GetAppletLaunchFlags at 10.356 seconds. Setter 48 was exercised by compiled tests and was not observed in that guest trace.
- In the earlier sleep-lock/NFC trace, acquisition/event export completed at 4.927 seconds, NFC System initialization at 4.931 seconds, and missing GetQuestFlag stopped execution at 4.944 seconds. That getter gap is now resolved.
- Earlier failed iterations were retained locally, including the original unsignalled-event stall and the NFC request mismatch. No first HOME frame is claimed.

## Other known limits

Common command 350 remains an explicit experimental opt-in with unverified semantics. Common-state command 610 is now known from the supplied native handler to consume two float32 values with strict absolute-value bounds below 1; command 611 consumes a one-byte value normalized to its low bit. Their values are retained per process, but downstream consumer integration remains incomplete and is warning-labelled. Several AM interfaces, lifecycle transitions, power policies and other Horizon services still require implementation and testing.

The current AM source-registration inventory contains 182 CMIF bindings, 52 stub-log markers, seven unsupported-operation markers and four service classes without handlers. A selected 45-entry ABI backlog has 32 unregistered entries. These are inventory counts, not a compatibility score or a list of guaranteed boot requirements.

## References

- [libnx applet services](https://github.com/switchbrew/libnx/blob/master/nx/source/services/applet.c): sleep-lock acquisition, event wait, release and transient release contracts.
- [libnx NFC services](https://github.com/switchbrew/libnx/blob/master/nx/source/services/nfc.c): initialization payload, process-ID descriptor and map-alias buffer.
- [libnx settings services](https://github.com/switchbrew/libnx/blob/master/nx/source/services/set.c): Quest flag getter/setter and applet-launch flag getter/setter contracts.
- [Earlier emulator implementation](https://ni.4a.si/anonymous/yuzu/commit/src?id=2687a83f6a6f7fb98069d2b35a9972bc0c9027a1): an explicitly simplified immediate-acquisition policy, used as a comparison rather than a complete Horizon specification.

## Publication scope

This report contains original technical summaries and public API references. Firmware, keys, console identifiers, extracted assets, native disassembly, private profiles, raw logs and compiled packages are excluded. Original preservation inputs and physical hardware were not modified. Work reused the existing development checkout and kept the separate HOME Menu replacement project outside this scope.
