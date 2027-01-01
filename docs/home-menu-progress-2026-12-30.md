# Nintendo Switch HOME Menu execution research

Updated 2026-12-30. Experimental native Ryubing integration.

The objective is execution of the original qlaunch HOME Menu through Horizon high-level emulation. User-supplied firmware 22.1.0 is installed in an isolated local profile. A working HOME Menu screen has not yet been verified. This report is a development status record, not a runnable release.

## Current measured progress

The actual qlaunch executable passes the implemented system-applet proxy factories, an explicitly experimental common-command-350 compatibility response, thread-local handle initialization, HID system policy request decoding, and common-state commands 610/611. It creates display layers and initializes the audio renderer. These milestones do not establish complete service behavior or a working interface.

The latest batch fixes TIPC reply framing, result placement, field alignment and deferred service lookup. The real HOME run no longer throws in the former error-reply path. It passes display3000/3200 and waits for audctl, logged as unregistered at10.124 seconds. No host exception or guest fatal was recorded before the controlled stop. No HOME frame is verified.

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

## Applet launch flags

Commands 126/127 use an unsigned 32-bit settings mask. The references and local empty enum do not establish names or meanings for its individual bits. The implementation retains the entire mask verbatim, including high bits and unknown combinations, rather than inventing a supported-bit filter. It shares the runtime system-state lifetime and isolation used for Quest state. Zero is an explicit fresh-runtime policy, not an imported original-console value; restart persistence remains incomplete.

## Initial-launch record

The record is 32 bytes with 8-byte alignment: a 32-bit flags field at offset 0, a reserved word at 4, signed steady-clock seconds at 8 and a 16-byte clock-source ID at offset 16. The former three timestamp placeholders were replaced by the fork's existing SteadyClockTimePoint. Published flag bits 0, 8 and 16 describe completion, user addition and timestamp presence. Unknown bits and the full supplied record are retained.

Commands 75/76 marshal the record directly as raw CMIF data. Shared state is protected by a whole-record lock; reopened services see coherent snapshots and other emulated systems remain isolated. The explicit default is an all-zero unconfigured record. Original console settings have not been imported, and restart persistence remains incomplete. Runtime logs omit the clock-source ID; test fixtures use synthetic IDs. Reserved-field normalization beyond this opaque storage policy is not claimed.

## LBL save/load and virtual brightness

Commands 0-16 and 23 now implement save/load, current and applied brightness, virtual backlight status, dimming and automatic-brightness flags, supplied ambient values and unavailable physical-sensor status. The server registers one controller shared across sessions; synchronized runtime state belongs to that controller. A new server starts independently.

Saved/current/applied brightness are separate. Saving captures current brightness and the modeled dimming/automatic policy; loading restores them without implicitly applying brightness. Defaults are brightness 1.0, backlight enabled, dimming/automatic control disabled and zero ambient value. These are emulator defaults, not imported console settings. Saved state is RAM-only.

Libnx establishes the wire contracts and brightness range. Normalization of nonfinite/out-of-range floats, save/load side effects and exact persisted policy fields remain simplified HLE choices rather than verified hardware behavior. The ambient reply has a uint32 flag followed by a float32 value. Boolean payloads occupy one byte within a four-byte-aligned CMIF reply. Switch requests accept uint64 fade values but transition immediately. Fade timing, dimming curves, automatic adjustment, persistent storage and brightness effects on rendering remain unfinished. No host brightness or power settings are changed.

## LDN monitor factory and shared state

MonitorServiceCreator command 0 returns one typed monitor service object without a raw payload. Child commands 100/101 initialize/finalize observation, and command 0 returns a four-byte network-state value. Each factory call creates a child with independent lifecycle; closing one does not close other monitors or user network clients.

One server-owned registry is shared with the existing user factory. Existing user state changes and initialization failure publish enum-only snapshots; disposal retires their runtime tokens, and late callbacks cannot resurrect retired entries. A new server has an independent registry. With no active user state, an initialized monitor reports None. Opening a monitor does not initialize a network client, start sockets, resolve DNS or modify host network settings.

Repeated initialization/finalization are idempotent emulator policy; queries before initialization return InvalidState, and disposed objects reject later calls. Multiple user entries use the most recently updated non-None state. These policies are explicit approximations, not verified native ownership/error rules. Registry locks are released before existing user event/network operations. Live multiplayer integration remains untested. Monitor network-data commands 1/2/4/5 remain unimplemented pending structure, state and snapshot verification.

## HOME scheme-model getter

Command 185 takes no input and returns one raw unsigned 32-bit value. The handler reads atomic runtime system state, so reopened settings services share it and new systems remain isolated. Unknown/high bits are preserved. There is no invented IPC setter or model enum, and the value is independent of theme, docked mode, Quest and setup-completion flags.

Zero is an explicit emulator default, not an imported calibration value, ProductModel identity or verified native shell model. The libnx wrapper establishes the ABI but not value meanings. Calibration/debug-override resolution and restart persistence remain unimplemented. Search-indexed earlier emulator code also shows a zero response, but the comparison page could not be opened directly during this work; it is supporting context, not native verification. Passing qlaunch's getter does not establish complete visual/model compatibility. Related shell-color command 174 remains unimplemented and unobserved in this trace.

## Startup batch: settings, ambient policy and NS notification state

Settings commands 37/38 now use one serializer for supported ASCII strings, int32 and booleans. Reads copy the available prefix and report actual bytes written, including safe empty/truncated buffers; the size query returns the full encoded size. This removes string fallthrough and unchecked numeric writes. Missing-key policy and unsupported types remain incomplete. The serial getter now writes the existing synthetic placeholder into a full zero-padded 24-byte record instead of reading a short span. No console serial was imported or disclosed.

AM and the runtime LBL server share one per-system ambient-sensor state. Both report no physical sensor and return the same normalized supplied virtual reading. Reopening clients preserves state; new systems are isolated. This resolves the conflicting availability/lux replies found by the audit.

NS commands 9/10/0 now share a server-owned manual-clear event and an explicit no-task background state. Event export returns one copied readable handle and neither signals nor clears it; command 10 signals it. A notification does not create a downloaded/ready update task. The actual event signal is notification availability, so exporting a client-cleared event does not rearm it.

The backend disposes session objects on each close. The NS interface therefore does not own disposal; the server explicitly retires its shared state and closes owned handles at shutdown. Event export/signal/destruction use kernel-before-state synchronization. Unit tests model callback ownership, reset, reopening and concurrent retirement; full live-kernel handle closure/shutdown stress is not claimed. Actual qlaunch event export is confirmed. No download/apply/transfer backend was added.

## Startup batch2: OLSC and PSC boundary

Both OLSC registrations now use their own 0/1 port enum. PSC constructs its specialized acceptor for all three ports. The source port audit compares 64 explicit enum registrations and now reports zero mismatches, with no unresolved parser files. This does not validate every static/computed port path or runtime resource/guard rule. PSC's endpoint protocols remain empty and were not observed in this guest trace; wiring is not power-state support.

The system OLSC root selects the modern getter on firmware18+, using installed version metadata; the user port stays on its application endpoint. Getter10000 returns a typed system-service object. System100/101 expose an explicitly empty offline error list/count,104 returns a handle-holder object, and holder0 exports a copied readable idle event. Legacy self-getter10000 is retained. The verified error-record extent is48 bytes; no populated errors or console cloud history are imported. Populated record semantics and nonzero list-size units remain unimplemented.

The error event is server-owned, independent of client/holder closure and initially idle. No fabricated error, cloud task, backup/restore, transfer completion or power transition is reported. Tests cover model ownership/retirement, not exhaustive live kernel handle-close stress. Unknown root1000 is not registered with a guessed reply.

## Startup readiness planning

A reproducible source/reference audit maps 28 selected libnx settings contracts to local registrations; 19 lack registrations. A separate LBL audit maps 18 startup contracts, now all registered. Only actually observed calls are marked observed; other entries are candidates, not mandatory boot requirements or predictions of exact call order.

The current observed blocker is audctl availability. Its server class exists but AudioService never starts it, and its controller has no commands. The next grouped plan covers startup/readiness/shutdown together with verified audio-control query/state contracts. No audctl command was reached yet. Display native capability semantics and live late-registration/close-race coverage remain separate verification debt. Every batch is followed by relevant edge/negative checks, regressions, native build and an actual HOME Menu run.

Setup-state risks remain on the plan after the verified layout fix: a legitimate completion written by a future setup applet would currently reset on a new runtime; timestamp validity must remain consistent with its clock source; and copied settings-save formats must be verified separately from the raw IPC record. No artificial setup completion, invented user account or fake applet completion is planned as a shortcut.

The readiness plan also covers initial/overlay applet selection, EULA record sizing, notification/account arrays, TV/sleep policy, wireless/controller flags and HOME scheme/model data. Its stall-response matrix specifies evidence and next steps for missing commands, malformed IPC, guest fatal results, unsignalled events, applet lifecycle handoffs, absent frames or input, profile/content dependencies, persistence resets and locked build outputs. Successful source registration remains separate from working behavior.

## OLSC transfer observer batch

System command0 now returns a typed transfer-list controller. Controller5/9 return separate end/start notification holders; holder0 exports a copied readable event. Each channel is server-owned, shared across reopened clients and initially idle. The error-change channel remains independent. Server retirement rejects later queries/exports and destroys each owned channel once. No cloud transfers, imported save history or task-completion signals are fabricated.

Controller16 accepts a byte selector and returns a uint32 count. The selector meaning remains opaque; the empty offline view returns zero for every selector. The internal processor rounds this one-byte field up to two-byte input alignment. An original emulator change supports this shape; full native behavior is not claimed. Legacy counts, task enumeration/details/progress and newer factories remain unregistered. Stopper8 has a documented object shape but unresolved suppression lifetime/refcount, so no no-op object was added.

Seven extra multi-case regressions cover versioned getter propagation, all256 selectors, generated object/raw/copy-handle metadata, malformed and truncated requests, independent channels, reopened holders, null handles, isolation, retirement and concurrency. Unit event callbacks model lifetime/locking; live duplicate-handle close/reset/shutdown stress remains unverified. Real qlaunch confirms the controller and both event-holder exports, not count16.

TV settings39/40 have since been added in batch4. Related EDID41/42 remains an unimplemented candidate, not an observed request. Host display settings remain outside this guest-settings work.

## TV settings batch4

Commands39/40 now get/set the complete32-byte raw TV settings record. The existing record was corrected: underscan uses uint32 and the four enum fields use int32; flags remain uint32. Whole-record state belongs to the emulated system and is shared across reopened services. Snapshots are copied by value and protected against concurrent mixed records.

Fresh runtime uses explicit emulator defaults: flags0, automatic resolution/RGB, no HDMI content/CMU effect, underscan0 and gamma/contrast1. These are not imported console settings or verified hardware defaults. The setter preserves the complete input bits, including unknown flags/enums and nonfinite float payloads. Native rejection/normalization is unverified; this is an opaque storage policy. No existing renderer consumer was found, so color/scaling effects, restart persistence and original settings-save import remain incomplete. Future consumers must validate values at their boundary.

Seven new multi-case tests cover extent/packing/offsets/types, exact generated raw ABI, every truncated request-word size, unexpected descriptors, defaults, arbitrary/boundary records and NaN payloads, caller/server snapshot ownership, reopening, isolation and concurrent whole-record reads. The actual HOME run passed getter39, then failed display capability enumeration3000. Setter40 has direct-test evidence only. No HOME frame is verified.

## Display capability batch5

VI system commands3000/3001/3002 now return bounded mode/RGB/content lists with64-bit display input/count output and type6 output arrays. Historical client metadata supports a16-byte,4-byte-aligned mode record, correcting the existing forced96-byte declaration. Current-mode3200 and enumeration use the same per-system provider and the backend's existing docked/handheld dimensions. Native field semantics and full firmware22 coverage remain incompletely verified;60Hz and the final zero word are virtual policy.

The existing five named display IDs are preserved as backend aliases. Unknown IDs and invalid dimensions return errors with zero outputs. Lists clear the supplied span, write complete records and count entries written. RGB/content lists expose only an opaque default code0. Native short-buffer/count-query rules and code meanings remain unverified. These are explicit provisional HLE policies, not physical EDID or host monitor capability claims. Saved TV preferences, applied-state setters and rendering/persistence integration remain separate.

The first HOME test exposed an overly restrictive ID0-only gate and entered guest fatal. The gate was corrected against the existing five-name catalog, and a new regression opens/closes every named display and queries capabilities. After full retesting/rebuilding, real qlaunch passed mode enumeration for display2 and current-mode lookup. It then failed in the service manager's TIPC error-reply builder. No HOME frame was verified.

Nine new multi-case checks cover record/generated IPC layouts, malformed/truncated requests, partial buffers and guard bytes, invalid IDs/dimensions, overflow boundaries, permissions, reopened/shared/isolated policy, all named IDs and concurrent dimension snapshots. Two added synthetic audit probes showed successful TIPC reply preparation returned normally while error preparation reproduced ArgumentOutOfRangeException. At that stage the error builder omitted the TIPC type and triggered CMIF padding; the generated failure branch also needed result-serialization/defer review. Batch6 addresses those paths and identifies an internal deferred audctl lookup.

## TIPC and deferred-service batch6

TIPC replies now preserve their tag and place the32-bit result before output data. Per-field alignment in parameter order replaces unaligned packing. Success payload padding is initialized; ordinary failures serialize only the actual result and no success handles/data. Short reply buffers are guarded before handler side effects. Internal request-context/deferred results do not become guest error packets. The separate CMIF layout is regression-tested.

SM now keeps each deferred session's original256-byte request and retries on successful service registration. A still-missing service parks again without polling. Peer-close notifications remain armed; free/retirement removes queue entries and snapshots, and shutdown handles pending wait-list sessions. Wake-all is a bounded emulator strategy rather than a claim of native service-keyed scheduling. Native session limits bound the entries. Full live late-registration, close-race and shutdown stress remains unverified.

Twelve new multi-case checks cover production-generated success/error layouts, aligned inputs/outputs, nonzero failure preservation/no error handles, short/exact output extents, malformed descriptors, no-reply internal results, CMIF separation, saved SM lookup resolving after synthetic registration with a moved fake handle, owner/duplicate/session-limit/unregister behavior, sanitized service-name diagnostics, cancellation/reuse/retirement and contention. Fake port callbacks use the same ServiceManager paths while avoiding firmware/kernel operations. Existing native port operations remain the default implementation; native access-control completeness is not claimed.

The previous error-builder probe now returns4 raw bytes without exception. In real qlaunch, display3000 passed at10.020 seconds,3200 at10.112 seconds, then audctl lookup deferred at10.124 seconds. One defer log and no pre-stop host exception/fatal were recorded, with no further log activity for13.3 seconds. The run was intentionally stopped; it did not exit successfully or display a verified HOME frame.

Source review confirms AudioService starts four other workers but omits AudioControllerIpcServer, whose audctl endpoint/controller is empty. A broader explicit activation audit covers98 server declarations: this concrete class lacks a Create reference; the other unmatched declaration is an abstract helper. A reference is not proof of live readiness. The next family must add the worker/readiness count/shutdown and verified commands together. Host volume/mute remains outside guest audio-control policy.

## Validation

- All 158 compiled regression checks passed locally.
- In batch6 HOME, display3000/3200 passed, and audctl lookup parked at10.124 seconds without the previous TIPC exception. No pre-stop host exception/fatal or HOME frame. The old builder-failure probe now returns normally; live late-registration replay is not claimed.
- In the earlier corrected batch5 HOME run, display3000 passed at5.282 seconds and3200 at5.285 seconds, then the SM TIPC error-reply builder threw at5.299 seconds.3001/3002 were directly tested only. No HOME frame verified; the earlier ID-gate failure was retained locally.
- In the earlier batch4 HOME run, TV getter39 passed at4.993 seconds, followed by missing SystemDisplayService3000 / ListDisplayModes at5.013 seconds. Setter40 was directly tested; no HOME frame verified.
- In the earlier batch3 HOME run, transfer factory0 passed at4.833 seconds, end-event export at4.856 seconds and start-event export at4.858 seconds. Settings39 stopped execution at4.876 seconds; no HOME frame was verified. Count16 was directly tested but not observed.
- The final native Debug build completed with zero warnings and zero errors.
- Sleep-lock tests cover availability, repeated acquisition, release, transient reacquisition, shared events, interface closure, process retirement, process-ID reuse, isolation, synchronization ordering and contention.
- NFC tests inspect the generated request processors across six interfaces, accept the observed PID/buffer shape and continue rejecting missing PID descriptors or truncated input.
- Five Quest tests cover the paired boolean ABI/generated registrations, true/false round trips through both services, reopened sessions, isolated system instances/reset policy and concurrent access.
- Five launch-mask tests cover the unsigned ABI/generated registration, each of the 32 bits and combined masks, reopened sessions, independence from Quest state, system isolation/reset policy and concurrent whole-value reads.
- Six initial-launch tests cover actual managed sizes/offsets and endian layout, signed seconds, the full source-ID width, generated raw-record metadata, unconfigured defaults, exact opaque round trips, snapshot ownership, shared/isolated state and concurrent whole-record reads.
- Five added LBL checks cover generated IPC sizes and ambient offsets, save/load/apply ordering, independent server state, virtual switches/sensors and VR independence, finite/range handling and concurrent access.
- A Debug run exposed an older TLS test fixture that released an unowned memory reference. The fixture now acquires its own reference before cleanup; production memory-management code was unchanged, and the full suite passed.
- Five added LDN checks cover generated object count and raw sizes, child lifecycle/state ABI, offline observation, independent monitor closure, shared state updates, server isolation, retired callback handling and concurrent disposal/publication. Connected-state fixtures are synthetic; no live multiplayer test is claimed.
- Four added scheme-model checks cover generated raw ABI/object count, explicit default independence, unsigned high-bit retention, shared reopened services, system isolation and concurrent whole-value reads.
- Eleven new batch regressions cover bounded settings representations and size queries, stable serial layout, AM/LBL shared/isolation policy, generated NS byte/handle ABI, idle/notify state, reopening/reset, ownership, invalid export and concurrent retirement.
- The post-batch audit probes no longer throw in the four reproduced settings cases, and ambient replies agree. Proxy 201 remains a reference-shape rejection; creator 3 remains a version question.
- Seven new multi-case checks cover OLSC legacy/modern/user routing and invalid indices, all PSC acceptor mappings, typed/raw/handle metadata, malformed getter PID/handle and missing-list-buffer shapes, empty lists at boundary offsets/capacities, holder sharing, null/retired exports, isolated state and concurrent cleanup.
- In the earlier batch2 HOME run, OLSC System acceptance passed at 4.696 seconds with firmware major22, and getter10000 passed at 4.697 seconds. Missing child0 stopped execution at 4.706 seconds. Offline error-view calls have direct-test evidence and are not confirmed in that trace.
- In the earlier batch1 run, NS event 9 exported successfully at 4.962 seconds; OLSC port acceptance threw at 4.972 seconds. Only NS9 is individually confirmed from the new NS group; other batch behaviors have direct-test/probe evidence.
- In the earlier scheme-model run, command 185 returned the explicit zero emulator default at 4.860 seconds. Missing SystemUpdateInterface command 9 stopped execution at 4.868 seconds. No native calibration value is claimed.
- In the earlier LDN native run, LBL load passed at 4.753 seconds, the LDN factory at 4.757 seconds and monitor initialization at 4.759 seconds. Missing settings command 185 stopped execution at 4.773 seconds. Monitor state/finalize were unit-tested but were not observed in that guest trace.
- In the earlier user-launched LBL trace, LBL LoadCurrentSetting passed at 5.045 seconds and missing LDN MonitorServiceCreator command 0 stopped execution at 5.056 seconds. Only LBL command 1 is observed in this family; other registrations are tested directly.
- In the earlier initial-launch trace, qlaunch queried flags zero with no timestamp at 5.125 seconds, then stopped on missing LBL LoadCurrentSetting at 5.142 seconds. That LBL gap is now resolved. Setter 76 was exercised by compiled tests.
- In the earlier launch-mask trace, qlaunch queried zero at 5.147 seconds and stopped on missing GetInitialLaunchSettings at 5.161 seconds. That getter gap is now resolved; setter 127 was exercised by compiled tests.
- In the earlier Quest trace, qlaunch queried the Quest flag as false at 10.347 seconds and stopped on missing GetAppletLaunchFlags at 10.356 seconds. That getter gap is now resolved; setter 48 was exercised by compiled tests.
- In the earlier sleep-lock/NFC trace, acquisition/event export completed at 4.927 seconds, NFC System initialization at 4.931 seconds, and missing GetQuestFlag stopped execution at 4.944 seconds. That getter gap is now resolved.
- Earlier failed iterations were retained locally, including the original unsignalled-event stall and the NFC request mismatch. No first HOME frame is claimed.

## Deep compatibility review and follow-up

The original source/probe review recorded 21 open findings/risks plus one cleared suspicion. Startup batch1 fixes five baseline groups: the NS event export gap, settings string fallthrough, settings buffer capacity, serial record and inconsistent sensor policy. The register now tracks 20 open findings/risks, eleven fixed subsets and one cleared suspicion across32 rows. Batch6 resolves TIPC reply/alignment/deferred-SM paths under documented limits. Missing audctl activation/protocols, remaining display semantics, transfer protocols and still-empty PSC protocols are separately tracked. Counts are not a list of mandatory boot calls or a compatibility score.

Eight baseline probes reproduced four settings exceptions, library-proxy 201 request rejection and inconsistent sensor policy; the 160 reply suspicion was cleared and creator 3 was left for version verification. Post-batch probes confirm the settings/sensor fixes and retain the unresolved cases. Two reply-builder probes bring the audit total to ten. They originally reproduced the TIPC error-builder exception; both now return4 raw bytes after batch6. Audit mode still records the unresolved proxy/creator cases rather than asserting all probes pass. The normal suite now has 158 passing checks; test/native builds have zero warnings/errors. The latest service-file inventory covers 537 source files; inherited/generated bindings and marker limitations remain explicit.

Remaining source limitations include native applet/application lifecycle, HLE/dummy fallback, metadata lookup/cache/buffer problems, storage/queue/event handling, single-layer composition and stub display paths, non-Npad focus behavior, account/setup consistency and settings provenance/persistence. These are not all observed subsequent guest calls. Original preservation inputs and private profiles were unchanged.

## Other known limits

Common command 350 remains an explicit experimental opt-in with unverified semantics. Common-state command 610 is now known from the supplied native handler to consume two float32 values with strict absolute-value bounds below 1; command 611 consumes a one-byte value normalized to its low bit. Their values are retained per process, but downstream consumer integration remains incomplete and is warning-labelled. Several AM interfaces, lifecycle transitions, power policies and other Horizon services still require implementation and testing.

The current AM source-registration inventory contains 182 CMIF bindings, 52 stub-log markers, seven unsupported-operation markers and four service classes without handlers. A selected 45-entry ABI backlog has 32 unregistered entries. These are inventory counts, not a compatibility score or a list of guaranteed boot requirements.

## References

- [libnx applet services](https://github.com/switchbrew/libnx/blob/master/nx/source/services/applet.c): sleep-lock acquisition, event wait, release and transient release contracts.
- [libnx NFC services](https://github.com/switchbrew/libnx/blob/master/nx/source/services/nfc.c): initialization payload, process-ID descriptor and map-alias buffer.
- [libnx settings services](https://github.com/switchbrew/libnx/blob/master/nx/source/services/set.c): Quest/launch flag contracts and the uint32 scheme-model getter.
- [libnx time types](https://github.com/switchbrew/libnx/blob/master/nx/include/switch/services/time.h): steady-clock timepoint layout used by initial-launch settings.
- [libnx LBL services](https://github.com/switchbrew/libnx/blob/master/nx/source/services/lbl.c): the measured LoadCurrentSetting request and related backlight-state family.
- [libnx LDN services](https://github.com/switchbrew/libnx/blob/master/nx/source/services/ldn.c): monitor factory object output, lifecycle and state/data query contracts.
- [libnx NS services](https://raw.githubusercontent.com/switchbrew/libnx/master/nx/source/services/ns.c): copied update-notification event handle and paired producer request.
- [Historical client metadata](https://gist.github.com/hthh/f4318ad8e536b61ac26b7782ccac8df0):2018 display list signatures and16-byte current-mode raw output; not independent proof of every firmware22 field.
- [SwIPC interfaces](https://reswitched.github.io/SwIPC/ifaces.html): display-list IDs, raw counts and output array shapes.
- [libnx TIPC parser](https://switchbrew.github.io/libnx/tipc_8h_source.html): result-first response parsing; supplied local source was also inspected.
- [Atmosphere TIPC source](https://github.com/Atmosphere-NX/Atmosphere/blob/master/libraries/libstratosphere/include/stratosphere/tipc/tipc_deferral_manager.hpp): saved-request retry reference, read from the supplied source when online opening was unavailable.
- [Audio-control research](https://switchbrew.org/wiki/Audio_services#audctl): the newly observed service and candidate next command family.
- [TIPC research](https://switchbrew.org/wiki/HIPC#TIPC): direct payload framing for the next error-reply investigation.
- [OLSC service research](https://switchbrew.org/wiki/OLSC_services): modern root service-getter boundary and system child interfaces; later calls remain candidates.
- [Original emulator ABI comparison](https://git.plexi09.me/Plexi09/eden-miror/commit/ddbb6f221924eefb57b8a9b0c346462da56c4527): supports byte-in/uint32-out count16 and copied native handles; simplified task-info/completion behavior was not adopted.
- [Earlier emulator implementation](https://ni.4a.si/anonymous/yuzu/commit/src?id=2687a83f6a6f7fb98069d2b35a9972bc0c9027a1): an explicitly simplified immediate-acquisition policy, used as a comparison rather than a complete Horizon specification.

## Publication scope

This report contains original technical summaries and public API references. Firmware, keys, console identifiers, extracted assets, native disassembly, private profiles, raw logs and compiled packages are excluded. Original preservation inputs and physical hardware were not modified. Work reused the existing development checkout and kept the separate HOME Menu replacement project outside this scope.
