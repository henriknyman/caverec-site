# Changelog

All notable changes to **Cave Recorder (`caverec`)** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.3] - 2027-01-01

### Changed

- **Smooth Plugin Hot-Swapping & Responsive Console Control (Desktop & Cave Recorder Remote on iOS, iPadOS & Android):**
  - Added click-free crossfades when hot-swapping live Audio Unit and CLAP plugins so audio tails decay cleanly without abrupt cutoffs.
  - Added a fast continuous-gesture path in **Cave Recorder Remote** for fluid wireless fader rides, timeline scrubbing, and Stagebox mixing over local Wi-Fi.
  - Improved `60 Hz` Desktop Mix Console rendering responsiveness on full 77-strip sessions.

### Fixed

- **Real-Time Audio Engine, Dual Monitor Bus, External Plugins & `.nam` Amp Capture (Desktop):**
  - Aligned Dual Monitor Bus behavior across sidechain routing, processor bypass states, and plugin delay compensation.
  - Hardened out-of-process Audio Unit crash and state recovery on macOS with safe main-thread teardown, fixed Neural Amp Modeler (`.nam`) WaveNet numerical stability and latency alignment, and made delay, reverb, and phase-alignment state resets instantaneous on `Take` switches and transport jumps.
- **Disk I/O, Broadcast WAV (`BWF`) Crash Recovery, Offline Bounce & Multi-Camera Video (Desktop):**
  - Added automatic recovery of interrupted recordings and Broadcast WAV (`BWF`) header repair when reopening a `Session` after an unexpected shutdown, and surfaced disk-full and storage write errors immediately during recording so truncated stems are never silently committed.
  - Hardened offline `Mixdown` and `Stem Bounce` validation across soloed Subgroup Buses, pre-fader Aux Sends, and external sidechain keys so renders fail cleanly instead of producing silent or misrouted output, and preserved video recording backups safely on storage write errors.
- **Google Drive Cloud Sync, Account Isolation & Playlists (Desktop & Cave Recorder Remote on iOS, iPadOS & Android):**
  - Hardened Google Drive synchronization with strict version-tag (`ETag`) conflict protection, manifest-last download ordering, canonical Drive folder convergence, durable sync checkpoints, isolated account switching, and reliable Playlist deletion and restoration convergence across devices.
- **Cave Recorder Remote Connectivity, Camera Capture & Stagebox Parity (iOS, iPadOS & Android):**
  - Enforced strict isolation between local Studio Wi-Fi and Google Drive Cloud-Only modes, improved foreground UDP reconnection after app resume, hardened mobile camera recording against OS interruptions and low-storage conditions (including Android foreground-service stability), and unified OSC Stagebox `+48V` phantom-power scene recall and hold gestures.
- **Desktop Console Routing, Audio Repair, Undo & Audition Safety (Desktop):**
  - Fixed unrouted channel strips (with neither Master Bus nor Subgroup Bus assigned) so they remain genuinely silent during both live playback and offline `Mixdown` and `Stem Bounce` renders.
  - Improved **Clip Repair** automatic ceiling detection on clean low-frequency signals (such as bass and kick drum), hardened undo, `Take` split rollback, and undo history pruning, synchronized Master Bus mute state during **DAW MIX** Playlist and **Snapshot Fork** auditioning, and quarantined incoming remote recordings during Snapshot audition and read-only session previews.

## [0.9.2] - 2026-12-28

### Added

- **4-Surface Visual & Layout Harmony Overhaul (Desktop, Cave Recorder Remote on iOS, iPadOS & Android & Dual-Screen `480x272` Hardware Displays):**
  - Unified the **Warm Oxblood & Champagne** visual palette and a shared 52-icon vector console catalog across the Desktop DAW, Cave Recorder Remote on iOS, iPadOS, and Android, and dual-screen `480x272` hardware displays.
  - Added a docked **`TAKES`** drawer, integrated **Studio Coach** contextual guidance, a clearer **Channel Strip** focus hierarchy, a compact `1366x800` desktop layout with a Priority Banner Multiplexer and `LATENCY` overlay, scroll-compensated routing overlays, a docked Sharing and Comments panel, **Groovebox** popovers, and focus-safe numeric console controls.
  - Upgraded **Cave Recorder Remote** (iOS, iPadOS, and Android) with Stagebox fader gesture locks, 18-channel `+48V` safety badges, `44 pt` / `48 dp` touch targets, a persistent root mini-player, and a modal backdrop for overlays.
- **Playlist Audition Progress Scrubber & `±15 s` Seek Controls (Cave Recorder Remote on iOS, iPadOS & Android):**
  - Added a navigable timeline progress scrubber and `-15 s` / `+15 s` skip controls inside **Playlist Audition** for instant section jumping while reviewing mixes.

### Changed

- **Audio Engine, Routing Crossfades & Plugin Delay Compensation Parity (Desktop):**
  - Propagated live ADAT sample-rate switches cleanly across the audio engine, added click-free routing crossfades, and aligned plugin delay compensation across both live playback and offline `Mixdown` and `Stem Bounce` renders.
  - Hardened external Audio Unit and CLAP plugin hosting and smoothed `60 Hz` mix console rendering performance.

### Fixed

- **Recording Safety Guards & `+48V` Hold-Cancel Behavior (Desktop & Cave Recorder Remote):**
  - Unified recording safety interlocks across console actions and ensured `+48V` phantom-power hold gestures cancel immediately if the window loses focus or the pointer leaves the control.
- **Session Snapshots, Undo Coalescing & Resumable Cloud Sync (Desktop & Cave Recorder Remote):**
  - Preserved the **Studio Sampler** catalog reliably across `Snapshot` saves and recalls, refined console undo/redo coalescing, and hardened conflict-safe Google Drive sync with reliable pause and resume checkpoints.
- **Long-Take Mobile Camera Capture, Android Lock-Screen Transport & Wi-Fi Roaming Recovery (Cave Recorder Remote on iOS, iPadOS & Android):**
  - Fixed long-take (`> 512 MiB`) mobile camera recordings so multi-angle captures survive intact with frame-accurate hardware-clock audio-to-video alignment.
  - Added reliable Android lock-screen media playback transport controls and automatic local Wi-Fi and Bonjour roaming recovery when devices switch access points or reconnect.

## [0.9.1] - 2026-12-26

### Added

- **2-Step `+48V` Scene Recall Confirmation & Dedicated Control Room Monitor Level (Desktop & Cave Recorder Remote on iOS, iPadOS & Android):**
  - Added a 2-step `+48V` phantom-power confirmation prompt before loading X-Air or X32 hardware scenes from Cave Recorder Remote when a scene enables phantom power on any preamp, while enabling instant `+48V` OFF shutoff with no hold delay.
  - Added a dedicated smoothed Control Room Monitor Level control over wireless console sync, independent of the Master Bus fader.

### Fixed

- **Mobile Stagebox Safety & Complete 31-Band GEQ / Hardware FX Sync (Desktop & Cave Recorder Remote):**
  - Hardened `MIXER LOCK` ownership and automatic lock release when an engineer disconnects or drops off the local network.
  - Expanded wireless Stagebox snapshot synchronization so full 31-band graphic EQ and hardware FX parameters arrive intact across iOS, iPadOS, and Android without truncation.
- **Companion Pairing, Role Permissions & Transport Interlocks (Desktop & Cave Recorder Remote):**
  - Fixed paired-device role-downgrade and 6-digit Studio PIN rate-limiting edge cases across local network transports, improved wireless UDP peer stability across reconnects, and ensured remote transport controls respect active loopback latency tests, optical video calibration, and amp-capture sessions.
- **Wireless Console Mixer Precision & Host-Restart Recovery (Desktop & Cave Recorder Remote):**
  - Fixed remote fractional microsecond phase-delay precision, separated Stagebox headamp channels from DAW track indices, and prevented line-trim adjustments from overwriting analog preamp gain.
  - Fixed 1-based console `Snapshot` recall from Cave Recorder Remote, preserved simultaneous multi-tablet drags without clobbering sibling edits, and restored live channel meters cleanly after Desktop host restarts.
- **Remote 3-Mode `AUDITION`, Drum Machine & Studio Sampler Reliability (Desktop & Cave Recorder Remote):**
  - Fixed remote 3-mode `AUDITION` (`DEVICE`, `DAW FILE`, `DAW MIX`) mode handoffs, `Snapshot Fork` hold gating, and shuffle and named-range playback parity between Desktop and Cave Recorder Remote.
  - Fixed wireless Drum Machine and Studio Sampler state recovery after Desktop host restarts, aligned LFO rhythmic subdivision values across Desktop, iOS, and Android, and stabilized remote sampler waveform refreshes.
- **LAN Sync Convergence, Offload Protection & MP3 A/V Alignment (Desktop & Cave Recorder Remote):**
  - Improved Desktop and Cave Recorder Remote local Wi-Fi manifest sync convergence, protected locally offloaded and pinned `Take`s during LAN sync and storage quota cleanup, and enforced active-recording quarantine (`REC HOLD`) on incoming LAN sync and waveform requests.
  - Aligned raw-PCM MP3 playback delay (`1,057` samples) for tighter audio-to-video synchronization across `Take` review and multi-angle playback.

## [0.9.0] - 2026-12-22

### Added

- **Project-Scoped Playlists & Multi-Mode Studio Audition (Desktop, Cave Recorder Remote on iOS, iPadOS & Android, Dual-Screen `480x272` Hardware Controllers & `caverec-cli`):**
  - Added project-scoped **Playlists** (`<ProjectTag>/_Playlists/<Slug>_<ShortId8>/playlist.json`) to order `Take`s, named `Range`s, standalone `Marker`-to-end sections, and custom time spans across any `Session` in a `Project`. Items dynamically inherit `Take` titles, ranges, latest preferred audio versions, and default `Take` `Snapshot`s while supporting isolated per-item overrides.
  - Added track-numbered local audio symlinks (`FLAC > WAV > MP3`, with hard-link fallback on Windows) and deduplicated `Takes/` directory links inside `<ProjectTag>/_Playlists/`, alongside zero-duplication Google Drive shortcuts (`MP3 > FLAC > WAV`) and scoped **`Share Playlist…`** guest access (`Viewer`, `Commenter`, and `Editor` role enforcement).
  - Added the Desktop **Playlists** workspace and unified `28 px` **Studio Audition Bar** supporting two studio audition modes:
    - **Mode 1 (`DAW MIX`):** Loads each item's `Session`, `Take`, `Range`, and `Snapshot` into the live `TIMELINE` and Mix Console with clean DSP state resets, a non-mutating audition lease preserving the active **Live Mix**, and a non-destructive **Snapshot Fork** sandbox with independent undo/redo, crash-safe draft auto-save, automatic dirty-mix auto-advance hold, and explicit `Save Snap & Pin`, `Save as New Snap`, `Promote to Live Mix` (with automatic pre-fork backup), or `Discard` actions.
    - **Mode 2 (`DAW FILE`):** Streams stereo `.flac`, `.mp3`, and `.wav` `Mixdown`s and `Print`s directly through the post-Master-Bus studio monitor path (respecting Control Room `DIM`, `MUTE`, and `MONO`) without unloading or mutating the open `Session`.
  - Upgraded **Cave Recorder Remote** (iOS, iPadOS & Android) with `[ SESSIONS | PLAYLISTS ]` switching inside `TAKES`, a dedicated Tab 6 **`AUDITION`** workspace and docked mini-player offering 3-mode output switching (**`DEVICE`**, **`DAW FILE`**, and **`DAW MIX`**), local Wi-Fi (`:48049` / `:48048`) streaming and remote audition control, native screen-locked background audio with lock-screen and headphone range transport, and QR / deep-link playlist mounting.
  - Added **`BROWSE 2/2` (`PLAYLISTS`)** hardware display navigation on dual-screen `480x272` hardware controllers and full **`caverec-cli playlist`** CRUD, live session RPC bridging, and audition transport commands.

### Changed

- **Non-Blocking Studio UI & Focus-Preemptive Async Queues (Desktop & Cave Recorder Remote on iOS, iPadOS & Android):**
  - Offloaded heavy Playlist audio and M3U8 exports, Mode 2 stereo audio decoding and resampler setup/teardown, Mode 1 cross-session audition loads, polarity solver runs, plugin catalog updates, and session/playlist disk flushes from the Desktop UI thread into coalescing background queues with progress and cancellation support.
  - Rebuilt Mobile snapshot publishing, native engine commits, and iOS/Android Take and Playlist playback preparation as non-blocking asynchronous operations with zero main-thread filesystem polling, eliminating UI freezes on tab switches and rapid transport actions.
  - Added **Focus-Preemptive** download, cloud collaboration, and waveform queues: tapping Play on an uncached track in Cave Recorder Remote **`DEVICE`** mode immediately promotes it ahead of bulk downloads, preempts background transfers, displays `"Buffering Take NNN…"`, and begins playback automatically once ready; Desktop `Take` switches prioritize visible and inspected waveform lanes while cancelling superseded work; and background sync, export, and LAN hashing yield cleanly to active recording (**`REC HOLD`**).
- **Conflict-Free Multi-User Playlist Sync (Desktop & Cave Recorder Remote on iOS, iPadOS & Android):**
  - Unified Desktop and Mobile Google Drive playlist synchronization around commutative per-item last-writer-wins merging, embedded playlist and item deletion tracking, deterministic conflict revisions, and `ETag` / `If-Match` conditional writes so concurrent bandmate edits across devices converge reliably without blind overwrites, lost updates, or duplicate Drive folders.

### Fixed

- **Playlist & Multi-User Sharing Hardening (Desktop, Cave Recorder Remote & `caverec-cli`):**
  - Hardened Mode 1 audition and live recording interlocks (preventing background cloud reloads from overwriting unsaved `Snapshot Fork` edits and exiting Mode 1 cleanly on live record start), isolated browsed vs. playing project playlist catalogs across project switches, isolated `Add Takes` preview playback, preserved per-principal sibling playlist guest access during revocation and post-upload backfill, and hardened Viewer/Commenter role guards, QR deep-link metadata retention, and hybrid LAN/Cloud synchronization.
- **Android & iOS Take Playback & Tab-Leave Reliability (Cave Recorder Remote):**
  - Fixed concurrency races where out-of-order pre-play snapshots or in-flight seek states could leave play/pause indicators stale or trigger unintended hard seeks during multi-angle playback, and ensured leaving playback tabs pauses active, starting, and `.buffering` playback deterministically across Android and iOS.
- **Multi-Camera Video Rig, LAN Media Transfer & Stagebox Safety Hardening (Desktop & Cave Recorder Remote):**
  - Hardened multi-camera recording finalization with transactional `.bak` rollback, monotonic angle revisions, duplicate hardware UUID unbinding with calibration preservation, per-`Take` ingest serialization, path confinement, hardware presentation-timestamp audio-sample alignment, and USB camera unplug/replug recovery.
  - Hardened LAN media transfer integrity so client size mismatches never delete verified cached blobs or paused partial transfers, active recording rejects incoming blob pushes before disk hashing, mid-stream pauses frame cleanly without false I/O errors, and transient Google Drive `403` rate-limit responses back off and retry cleanly instead of stalling collaboration queues.
  - Enforced server-side `My Monitor` (`MyMonitorOnly`) and `Mixer Lock` authorization checks plus reliable-ACK `+48V` hold confirmation for remote hardware preamp and phantom-power changes, and prevented 5-second Stagebox telemetry lease renewals from overwriting the hardware RTA source.

## [0.8.7] - 2026-12-16

### Added

- **Timeline `WF GAIN` Control & 3-Mode Waveform Scale Selector (`LIN` / `LOG` / `GHOST`) (Desktop):**
  - Added a toolbar `WF GAIN` (`0` to `+42 dB`, with `Double-Click` / `Alt+Click` reset and click-to-type entry) and a 3-mode `LIN` / `LOG` / `GHOST` waveform scale selector to both the `TIMELINE` Row 1 toolbar and the `CHANNEL STRIP` mini-timeline toolbar, complete with Studio Coach help entries.
  - `LIN` preserves raw linear capture headroom (scaled visually by `WF GAIN`), `LOG` maps waveform peaks and RMS logarithmically across `-60` to `0 dBFS` so low-level acoustic and stagebox recordings remain legible, and `GHOST` layers a semi-transparent post-strip console-meter envelope (reflecting Input Trim, Rack processors, Fader, Mute, and Range Gain with plugin delay compensation) behind the solid raw waveform across both overview and zoomed-in sample views without disengaging `AUTO ZOOM`.

### Changed

- **Opt-In Camera Tracks, Template Camera Persistence & Clean Empty Slot 1 Default (Desktop & `caverec-cli`):**
  - Built-in templates (`GuitarBassDrumTrio001`, `MicAndGuitar001`, `Empty`, `XR18Base001`) and new sessions now start with `0` camera tracks present or armed by default, and camera tracks can be removed back down to `0` (`NO CAMERAS`).
  - Paired Cave Recorder Remote devices no longer auto-create or auto-record-arm camera tracks when opening or creating a session; custom session templates now persist configured camera tracks (names, hardware assignments, and arm states) across Desktop UI and `caverec-cli` template save and apply workflows.
  - Rack Slot 1 now starts `Empty` across all Track, Subgroup, and Master Bus channel strips instead of displaying an enabled placeholder `"Plugin"` slot, while preserving saved plugin hydration and one-click plugin assignment.

### Fixed

- **Flat Timeline Waveforms at Conservative 24-Bit Stagebox Headroom & Live Stereo Right-Channel Capture (Desktop):**
  - Fixed an issue where recording at conservative 24-bit stagebox or preamp levels (`-30` to `-45 dBFS` raw input boosted in the Mix Console) rendered flat horizontal lines in `TIMELINE` during and after recording.
  - Fixed live stereo recording rolling capture and console meter routing so right-channel audio on stereo-linked tracks is read directly from the right hardware input instead of being ignored or synthesized from the left channel.
- **Studio Durability & Stabilization Sweep (Desktop & Cave Recorder Remote):**
  - Resolved 28 reliability and durability issues across Broadcast WAV (`BWF`) and RIFF disk I/O, atomic session persistence, Google Drive cloud sync, and Mix Console and Video calibration.
  - **Disk I/O & Atomic Session Persistence:** Hardened `_Mixes/` and `_Exports/` project index symlink resequencing, transactional rollback during `Take` split and surgery operations, rack slot collision guards, empty snapshot filename checks, and path confinement for `.nam` and Cabinet IR library files.
  - **Google Drive Cloud Sync:** Added direct-to-disk download retry truncation protection, hardened post-record queue durability during busy sync periods, and unified background sync worker lanes with centralized disk-full and retry handling.
  - **Mix Console, Audio Repair & Video Calibration:** Resolved edge cases across overdub `Pass` comp preview, keyboard focus masking, Amp Rig Cabinet IR loading, strip collision sync, and external plugin scanning.

## [0.8.6] - 2026-12-14

### Changed

- **Instant Local-First Cloud Collaboration & Decoupled Media Queues (Desktop & Cave Recorder Remote on iOS, iPadOS & Android):**
  - Rebuilt Google Drive and Google Calendar collaboration across Desktop and Cave Recorder Remote around a local-first cache and durable coalescing background outbox: posting or deleting comments, editing or adopting nicknames, tapping Band Schedule availability, creating or responding to Meetups, and granting scoped Drive shares now reflect immediately in the interface instead of waiting on network round-trips.
  - Separated lightweight collaboration sync from bulk audio and video media transfers on iOS, iPadOS, and Android so comments, schedule updates, nickname edits, and share links never stall behind large WAV, MP3, FLAC, or multi-camera video uploads and downloads, and kept local storage offload and quota controls active during background transfers.
  - Coalesced rapid Band Schedule availability edits into a single Drive update, enabled instant cached week switching, cancelled unsent comment post-and-delete pairs locally with zero network requests, serialized rapid nickname edits to prevent orphaned remote comments, added per-item Retry and Discard controls for failed cloud actions, matched iOS scoped Share automatic MP3 upload behavior with Desktop and Android, queued busy post-record and bounce auto-sync jobs durably on Desktop, and delta-merged Desktop session hydration so concurrent preference changes are preserved.

### Fixed

- **X-Air & XR18 Stagebox 4-Domain Routing Matrix, Auto-Taps & Channel Source Switching (Desktop, Cave Recorder Remote & `caverec-cli`):**
  - Aligned X-Air and XR18 `ANALOG OUTS` (`AUX XLR OUT 1..6`) and `ULTRANET P16` (`01..16`) routing wire codes with all 56 hardware sources (`Ch 01-16`, `Aux L/R`, `FX Return 1-4`, `Bus 1-6`, `FX Send 1-4`, `Main L/R`, and `USB 01-18`) and separated `MAIN XLR L/R` and `PHONES OUT` into an 11-option stereo pair selector (`LR`, `MON`, `USB 1/2..17/18`).
  - Added automatic tap-point switching (`POST` to `AIN` when patching `Aux` or `P16` outputs directly to input channels so signals pass even when Main PA faders are down, and `AIN` to `POST` when patching back to `Bus 1..6` or `Main L/R`).
  - Automatically toggled channel preamp source mode (`rtnsw`) when patching analog inputs or USB returns in `CH INPUTS & VSC`, surfaced stagebox status banners across all four `STAGEBOX` tabs (including explicit offline or loading feedback on non-interactive routing clicks), enforced per-domain `--src` bounds in `caverec-cli stagebox route`, and corrected mobile Cave Recorder Remote stagebox routing labels and source wrap bounds on iOS, iPadOS, and Android.
- **Cave Recorder Remote Floating Overlays for `Take` Rename & Band Schedule Popups (iOS, iPadOS & Android):**
  - Moved `TAKES` `Rename…` dialogs and Band Schedule `Hours…` and `Schedule Meetup…` popups out of scrollable containers into centered root floating modal overlays on iOS, iPadOS, and Android so popups always appear in view regardless of list scroll position, preserve scroll offset and keyboard text focus, and dismiss cleanly on backdrop tap or Android Back navigation.
- **Clean Cross-Session Console Reset & Latency Warning Hygiene (Desktop):**
  - Replaced partial slot clears on New Session and Session Open with a full 4-domain atomic console reset across Tracks, Subgroups, Aux Returns, and the Master Bus so built-in processors from the previous session (such as lookahead `Drum Trigger`, `Gate`, `Repair`, or `Amp Rig`), integrated `Broadcast Meter` loudness readings, and stale `Live Monitoring Latency Warning` or `Playback Compensation` banners never carry over into another session.

## [0.8.5] - 2026-12-12

### Added

- **Native `Drum Trigger` & Acoustic Drum Reinforcer Processor (Desktop Console, Dual-Screen Hardware Controllers & `caverec-cli`):**
  - Added **`Drum Trigger`** (`TRIG`, expanding the movable built-in console rack to 15 native `Processor`s) across Tracks, Subgroups, Aux Returns, and the Master Bus to rescue or reinforce acoustic drums (such as wire-off snares or thin kicks) at the drummer's exact unquantized timing and dynamic velocity.
  - **Four Sound Sources & Unified Session Sample Pool:** Trigger 4-voice polyphonic samples directly from the session's 64-slot **Studio Sampler** (`SAMPLER` with `SINGLE`, `RR` round-robin, and `VEL MAP` velocity-ranked slice modes, `Range -> Sampler` cross-`Take` rescue, and inline `Import Sample…`), live-mirror any **`GROOVEBOX PAD`** (`Pad 01..16`, staying synchronized with Desktop, Cave Recorder Remote, and hardware controller edits), or synthesize reinforcement inline with built-in **`SUB KICK`** and **`SNARE WIRES`** analog drum voices, shaped by `DYNAMICS`, `SOFT`/`LIN`/`HARD` velocity curves, deterministic `HUMANIZE`, `START`, `ATK`/`HLD`/`DCY` envelope shaping, `PITCH`, and stereo `HPF`/`LPF` tone filters.
  - **Bleed-Immune Detection, Dual Routing & Phase-Coherent Latency Engine:** Supports inline **`STRIP IN`** blending (with optional external `SIDECHAIN` differential bleed rejection from overheads or hi-hat) and dedicated parallel **`SIDECHAIN`** trigger tracks, backed by a bandpass transient detector (`THRESH`, `HYST`, `DETAIL`, `HOLDOFF`, `DET HPF`, `DET LPF`, `SIDECHAIN LISTEN`), delay-compensated **`LOOKAHEAD 4 MS`** onset-foot tracking with microsecond **`PHASE TRIM`** (`-4000` to `+10000 µs`) and polarity (`Ø`), manual **`LIVE 0 MS`** mode, and automatic **`LIVE 0 MS (LL)`** zero-latency fallback whenever top-deck **`LOW-LATENCY`** monitoring is engaged (keeping reinforcement active instead of bypassing).
  - **Offline Assistive Solvers (`LEARN` & `AUTO PHASE`):** Added one-click **`LEARN`** to calibrate detector bandpass filters and threshold from the active `Take` range, and **`AUTO PHASE`** to solve polarity and microsecond phase alignment maximizing `30–250 Hz` constructive low-end punch, both committed as single reversible undo actions.
  - **Desktop Console Deck, Hardware Controller Parity & `caverec-cli` Automation:** Added the `DRUM TRIGGER & REINFORCER` inspector deck with a scrolling **`HIT-VELOCITY & DUAL-THRESHOLD TRACE`** (draggable threshold and hysteresis rails plus live fired and rejected hit markers), 4-bank encoder control on dual-screen `480x272` hardware controllers, and `caverec-cli` automation (`rack insert ... drum_trigger`, `rack trigger-source`, `rack trigger-learn`, and `rack trigger-auto-phase`).

## [0.8.4] - 2026-12-08

### Changed

- **Instant Mobile Cloud Session Catalog & On-Demand Default Audio Downloads (Cave Recorder Remote on iOS, iPadOS & Android):**
  - Rebuilt Google Drive Cloud Sync in Cave Recorder Remote as a two-phase progressive pipeline: `Session` and `Take` catalogs are committed and shown in `TAKES` immediately before any audio or video transfer begins, and media transfers now commit incrementally per `Take` so cancellations or network drops never discard discovered sessions or completed downloads.
  - Changed Google Drive `Take` audio (`MP3` and `FLAC` `Mixdown`s and `Print`s) to download on demand by default instead of pulling every `MP3` across an entire project upfront, while preserving local Studio Wi-Fi sync behavior and 1-tap on-demand downloads.
  - Added an opt-in **`CLOUD AUTO-MP3`** toggle (off by default) in the `STORAGE` drawer on iOS, iPadOS, and Android for musicians who prefer automatic offline `MP3` caching from Google Drive.

### Fixed

- **Empty `TAKES` Catalog on Shared Google Drive Projects & Scope-Upgrade Recovery (Cave Recorder Remote on iOS, iPadOS & Android):**
  - Fixed a regression where large shared Google Drive projects showed zero sessions in `TAKES` while waiting for bulk `MP3` downloads or after a sync interruption, and fixed unreadable flat sync manifests so they fall back cleanly to hierarchical `Session` and `Take` folders.
  - Triggered automatic cloud sync after upgrading Google Drive authorization to full shared-drive access when a project is already linked, as well as when re-selecting an empty active project or opening Cloud `TAKES` with zero sessions loaded.
  - Added an inline **`Grant Shared Drive Access…`** action and a clear status prompt when a linked project shows zero sessions under limited Drive permissions instead of reporting zero uploads and zero downloads.
- **Google Workspace Shared Drive Listing Parity (Desktop & Cave Recorder Remote):**
  - Fixed Google Drive folder listing queries across Desktop and Cave Recorder Remote (`corpora=allDrives`) so band projects hosted on Google Workspace Shared Drives enumerate sessions and takes reliably.

## [0.8.3] - 2026-12-08

### Changed

- **Warm Oxblood & Champagne 4-Surface Palette (Desktop, Cave Recorder Remote on iOS, iPadOS & Android, and Dual-Screen Hardware Controllers):**
  - Harmonized Cave Recorder Remote on iOS, iPadOS, and Android with Desktop's warm studio console aesthetic by replacing cold electric blue general chrome with Oxblood Burgundy primary actions and active navigation tabs, paired with Soft Champagne secondary controls, utility toggles, cloud cards, progress bars, and muted metadata pills.
  - Preserved cool cyan strictly for authentic audio engineering signals (`Ø` polarity invert, Groovebox metallic voice archetypes, and digital input trim indicators) and kept all core studio tallies (`REC`, `SOLO`, `MUTE`, `SOF`, `+48V`, and `SIGNAL LOCK`) unchanged.
  - Added 6 canonical design tokens (`burgundy_border`, `burgundy_text_on_accent`, `champagne_accent`, `champagne_border`, `smoked_oxblood_top`, and `smoked_oxblood_bottom`, expanding the shared 4-surface palette to 55 tokens with verified WCAG AAA contrast) across Desktop, iOS, iPadOS, Android, and dual `480x272` hardware displays.
- **Unified Action-Matched Transport & Playback Controls (Desktop & Cave Recorder Remote on iOS, iPadOS & Android):**
  - Standardized Play and Pause controls across Studio Transport, `TAKES` rows, the docked Mini-Player, and the full `PLAYER` to match Desktop: `▶` Play actions render in Emerald Green when idle or paused, active playback status tallies remain Emerald Green, and `⏸` Pause actions render in Warm Amber while actively rolling.
- **Desktop `PROJECT` Smoked Oxblood Outer Frame & Warm Band Schedule Availability (Desktop, iOS, iPadOS & Android):**
  - Replaced the raw walnut backdrop behind the Desktop `PROJECT` modal with a Deep Smoked Oxblood outer frame surrounding standard anodized obsidian inner panels (`library` bar, `cloud sync` bar, `NEW SESSION`, and `RECENT SESSIONS`), updated selection pills and bordered utility actions to Soft Champagne, and retained the single primary Oxblood Burgundy CTA.
  - Updated Band Schedule open-availability cells, `4 px` hour rails, and `ALL DAY` pills across Desktop, iOS, iPadOS, and Android from cold cyan to Soft Champagne alongside Emerald accepted RSVPs and Violet scheduled meetups.

### Fixed

- **Cave Recorder Remote Band Schedule Touch Scrolling, Modal Overlay Drags & VoiceOver Actions (iOS, iPadOS & Android):**
  - Fixed an issue in Cave Recorder Remote where releasing a horizontal or vertical touch scroll in the Band Schedule calendar or modal overlays could drop the next consecutive drag attempt: replaced ancestor pointer-event interception on Android with a non-interfering sibling touch barrier across all 9 modal overlays and `LAN Transfer` detail sheets, and switched iOS Band Schedule cells to simultaneous long-press/tap gesture recognition so nested horizontal and vertical scrolling run uninterrupted.
  - Restored VoiceOver accessibility actions on iOS Band Schedule cells.
- **Android Native Library Loader Fail-Closed Hardening:**
  - Hardened the Android native engine library loader so duplicate-classloader linkage failures fail closed with an explicit diagnostic instead of falling back to a mismatched native library or silently swallowing linkage errors.

## [0.8.2] - 2026-12-07

### Added

- **Visible Multi-Camera MP4 Transfer Progress & Symmetric Pause/Resume (Desktop & Cave Recorder Remote on iOS, iPadOS & Android):**
  - Added live Studio Wi-Fi camera `.mp4` transfer progress telemetry across Desktop and Cave Recorder Remote: a 24-segment LED overlay on pending `Cam NN` lanes in the Desktop `TIMELINE`, a `2 px` progress rail beneath the Top-Deck `REMOTE` pill, and a 32-segment LED transfer HUD inside the Desktop `REMOTE` workspace.
  - Added a unified Top-Bar sync split pill, a 20-segment LED transfer strip in `CAMERA`, harmonized 24-segment LED transfer bars, and `TAKES` card byte-offset resume controls across iOS, iPadOS, and Android.
  - Added bidirectional Pause and Resume controls from either Desktop or Cave Recorder Remote over local Studio Wi-Fi with lossless `64 KiB` byte-offset resume and automatic **`REC HOLD`** yielding whenever live recording starts.
- **Per-Print Background Download Queue & Pinned Player Progress Chrome (Cave Recorder Remote on iOS, iPadOS & Android):**
  - Added a per-print FIFO background download queue inside the expanded `MIX & PRINT` selector in `PLAYER` and `TAKES` so musicians can queue multiple `Mixdown` and `Print` versions or `MP3`/`FLAC` formats without single-button lockouts, complete with per-button `QUEUED` / `DOWNLOADING %` progress rails and a pinned top-right sync pill displaying live progress and `+N` queued job counts.
- **Single-Pass Multi-Format Mixdowns & Cloud OAuth Re-Authorization in `caverec-cli`:**
  - Added comma-separated multi-format rendering (`bounce mixdown --format flac24,mp3320`) so `caverec-cli` writes both 24-bit `.flac` and 320 kbps `.mp3` files in a single pass sharing one canonical `Mix<NNN>` sequence number.
  - Added `session cloud-sync authorize` (aliases `reauth` and `connect`, plus optional `--full-drive` scope upgrade) to complete interactive browser Google Drive re-authorization directly from `caverec-cli` and refresh live Desktop cloud sync status automatically.

### Changed

- **Unified 08:00 AM Studio Day Rollover & Chronological Stamp Handling:**
  - Unified the `08:00` local studio-day rollover (`08:00` to `07:59`) and `HHMM` / `YYYYMMDD-HHMM` timestamp parsing and formatting across Desktop, Cave Recorder Remote, and Broadcast WAV (`BWF`) `orig_date` metadata so late-night `Take`s and `Print`s sort and display chronologically across local and UTC midnight boundaries.
- **Canonical Default Paths & Flag Parity in `caverec-cli`:**
  - Updated `caverec-cli` `bounce mixdown`, `bounce stems` (with `--take`), and `export interchange` to default to canonical `<TakeFolder>/mix/`, `<TakeFolder>/bounce/`, and `<TakeFolder>/export/` paths, advance manifest counters, and refresh `<ProjectTag>/_Mixes/` and `_Exports/` indexes automatically so CLI renders appear immediately in Desktop `TAKES`, Cave Recorder Remote, and Google Drive sync.
  - Enabled comma-separated `--tracks` lists across `meter`, `phase`, `bounce stems`, `state dump`, and `strip list`, wired `rack sidechain` `--hpf-hz`, `--lpf-hz`, and `--listen` flags for built-in dynamics processors, and aligned CLI help and embedded studio workflow documentation.

### Fixed

- **Cave Recorder Remote Cloud-Only Nicknames, Lazy Drive Comments & Sticky Status Banners (iOS, iPadOS & Android):**
  - Fixed Cloud-Only `PLAYER` and `TAKES` nickname editing and comment loading by lazily resolving Google Drive `Take`, `Session`, and share scopes on demand across both hierarchical session folders and flat project layouts, preserving session tags on untagged session folders, persisting local nicknames and per-scope comment counts across cold launches, and routing status and error notices through sticky dismissible banners so live telemetry polls never clear unread messages.
- **Cave Recorder Remote Targeted Drive FLAC Lookup & Honest Download Alerts (iOS, iPadOS & Android):**
  - Fixed `FLAC` downloads failing with raw Google Drive 404 errors on large projects by querying the target `Take` folder directly before scanning the wider Drive tree, surfaced clear user-facing alerts when a requested file has not been uploaded yet, and synchronized open `PLAYER` print lists as downloads finish.
- **Android `PLAYER` to `TAKES` Playback Continuity:**
  - Fixed an Android Cave Recorder Remote issue where switching from `PLAYER` back to `TAKES` stopped active or starting `Take` playback instead of continuing uninterrupted into the docked Mini-Player bar.
- **Desktop `TAKES` Sync Badge Overflow & Fixed Table Column Clipping:**
  - Widened fixed `SYNC`, `COUNTS`, and `TAKE` columns in Desktop `TAKES` alongside sibling fixed table columns across `Project`, `Markers`, `Ranges`, `Stagebox`, `MIDI Sync`, and `Polarity` views (with word-wrapped descriptions) so sync badges such as `FULL SYNCED` and `MIXES SYNCED` never overflow or clip on `1366x800` or `1680x960` displays.

## [0.8.1] - 2026-12-07

### Added

- **Recording-Aware Background Engine (`REC HOLD`) & Streaming Print Conversion:**
  - Unified background job execution for streaming 24-bit `.flac` and 320 kbps `.mp3` `Print` conversions, bounces, and studio tasks with single-flight deduplication, OS I/O throttling, cooperative checkpoints, and automatic recording pause leases (surfaced as a **`REC HOLD`** indicator in the Top Deck) so background work yields immediately during live recording.
  - Added `caverec-cli` background job status reporting so scripted studio workflows can monitor queued and active background tasks.
- **Version-First `MIX & PRINT` Selector & Targeted Per-Print Cloud Controls (Cave Recorder Remote on iOS, iPadOS & Android):**
  - Prioritized offline Master Bus `Mixdown`s (`Mix<NNN>`, badged **`LATEST`**) ahead of live 2-track `Print`s (`Print<NNN>`, badged **`LIVE 2-TRK`**) across `TAKES`, `PLAYER`, the docked Mini-Player (with compact version prefix), and Google Drive primary MP3 resolution.
  - Added an expandable grouped **`MIX & PRINT`** version selector in `PLAYER` and an inline version drawer in `TAKES`, paired with targeted per-print cloud download and local-only device offload actions.
- **Dual-Screen Hardware Pad Controller Installer & Diagnostics (macOS):**
  - Bundled an air-gapped macOS installer for the standalone dual-screen hardware pad controller helper daemon and added clear macOS permission and MDM diagnostics when USB device access is restricted.
- **Stagebox Safety Gate, Adaptive `caverec-cli` Timeouts & Cloud Verification Sandbox:**
  - Added a `--confirm-48v` safety gate to `caverec-cli` `hw-snap load` so recalling hardware stagebox scenes cannot energize `+48V` phantom power unintentionally, along with adaptive per-command `caverec-cli` RPC timeouts and an explicit `--timeout-secs` override.
  - Added an isolated live Google Drive and Google Calendar integration sandbox for end-to-end cloud sync and meetup invite verification.

### Changed

- **4-Surface UX Studio Polish (Desktop, iOS, iPadOS, Android & Dual-Screen Hardware Controller):**
  - Unified design tokens, semantic colors, and vector iconography across Desktop, iOS, iPadOS, Android, and dual `480x272` hardware displays, replacing cryptic abbreviations with plain studio language (`Device Notifications`, `Sends on Faders` / `Bus Sends` / `Aux Sends`, `Download Stems`, `Drive App Setup…`, `Studio Wi-Fi Direct`, `ARCHIVE` / `ARCHIVED`, `LANE -` / `LANE +`, `GAIN REDUCT.`, `PHASE COMB`) and expanding contextual **Studio Coach (`[?]`)** coverage.
  - Refined Desktop workspace ergonomics with a 2-row `TIMELINE` toolbar (`LANE -` / `LANE +` and `REPAIR & COMP ▾`), a streamlined `MARKERS` bar (`Take: All Takes ▾`, `Open in Timeline`, and single-line marker rows), clean `1366 px` Top-Deck fit, `CHANNEL STRIP` Inspector slot synchronization, a hold-to-arm `+48V` safety rail, quarantined project tallies, aligned `STAGEBOX` columns, and a cleaner `Schedule` rail.
  - Upgraded the dual-screen hardware controller with 1:1 soft-key label parity, a wider `174 px` scope view, and geometric polarity indicators (`Ø`).
  - Improved mobile layouts across compact phones and tablets with tighter `TAKES` cards, at least `138 pt` fader throw in landscape `MIXER`, and full iPhone SE fit in `STAGEBOX`.

### Fixed

- **Live 2-TRK `Print` Capture Without Input Monitoring:**
  - Fixed live post-Master-Bus 2-track `Print` recording so full live audio is captured accurately even when track input monitoring is switched off.
- **Desktop Google Drive Sign-In & Cloud Sync Integrity:**
  - Fixed Desktop Google Drive OAuth sign-in client discovery so packaged builds locate configured OAuth client credentials reliably.
  - Hardened two-way Google Drive sync and sharing with manifest-last uploads, atomic multipart content-hash verification, mid-upload mutation guards, archived-file hydration guards, strict fast-forward causal pulls, Meetup RSVP merge protection, and Google Drive comment reply `@mentions`.
- **Cave Recorder Remote Cloud Playback, Media Lifecycle & Pairing Persistence (iOS, iPadOS & Android):**
  - Fixed mobile Cloud and Scoped Share playback stalls caused by zero-duration manifests, Android player suppression and Idle/Loading start races, foreground service and OAuth PKCE lifecycles, camera finalization, and HTTP cancellation and `Content-Range` guards, and persisted paired local-network control settings across mobile app restarts.
- **Offline Mixdown, Multi-Camera Video Export, DSP & Session Reliability:**
  - Fixed split-screen video mixdowns with late-starting cameras and Studio Black framing, 64-bit Version-1 MP4/AAC/NAL/stts container compliance, and exact rational timing in `.fcpxml` v1.9 multicam exports.
  - Fixed multi-hop `Subgroup` and `Aux` `Stem Bounce` Plugin Delay Compensation (`PDC`) alignment, Warm Limiter and audio repair bypass `PDC` reporting, automatic sample-rate conversion when playing or importing mismatched `Pass` WAV stems, and upfront rejection of undecodable stems.
  - Fixed cross-`Take` Phrase Patch and `PassLane` comping isolation, processor rack sidechain index mapping, acoustic phase-alignment confidence thresholds, and `.nam` amp capture slot, sample-rate, and `NaN` recovery.
  - Fixed Desktop session-switch commit handling, session reload Undo and external plugin reconciliation, Studio Sampler snapshot reclamation, dual-screen hardware controller daemon reconnect loops, `X32` (`:10023`) command guards and integer FX enum decoding, and active-recording RPC quarantine with transactional stagebox and plugin batches.

## [0.8.0] - 2026-12-05

### Added

- **Sharing Is Caring: Get-App QR, Scoped Drive Sharing, Timecoded Comments, Nicknames & Band Schedule (Desktop, iOS, iPadOS & Android):**
  - **3-Variant `GET APP` Camera QR Codes & `caverec.app` Short Routes:** Added selectable `iOS App Store` (`caverec.app/ios/`), `Google Play` (`caverec.app/android/`), and `caverec.app` camera-scannable QR codes in Desktop `REMOTE` (`Cmd/Ctrl+0`), Cave Recorder Remote (`PAIR` and `TAKES`), and inside every `Share…` modal or sheet, backed by static zero-cookie redirect and smart-link landing pages (`caverec.app/ios/`, `caverec.app/android/`, and `caverec.app/open/`).
  - **Scoped `Project`, `Session` & `Take` Google Drive Sharing:** Share a single `Take` (`Commenter`), a single `Session` (`Commenter`), or an entire `Project` (`Band Member` Editor with Schedule access vs. `Guest` Commenter) from Desktop or Cave Recorder Remote while keeping sibling recordings private on Google Drive. Sharing a local `Take` or `Session` automatically converts unencoded `Print` audio to `320 kbps MP3` and uploads the target scope before granting access. Supports studio Wi-Fi instant guest pairing (`PAIR GUEST`), automatic off-Wi-Fi optical fallback (`Show My Guest QR` / `Scan Guest's QR`), 1-tap `Recent Collaborators`, optional `Unlisted Link` (`Commenter`), and native OS Share Sheets (`caverec.app/open/`).
  - **Timecoded Google Drive Comments, `@<email>` Mentions & Notifications Inbox:** Added a chat-style `Comments` drawer and sheet synced two-way with Google Drive comments on every `Take` (anchored to `.mp3` mix files with multi-mix aggregation), `Session` (`SESSION_COMMENTS.md`), and `Project` (`PROJECT_COMMENTS.md`). Includes 1-tap live playhead timestamp insertion (`+ MM:SS.d`), clickable `[MM:SS.d]` timecode pills that seek the Take Player or Desktop playhead directly to that position, `@<email>` collaborator autocomplete, own-comment deletion, and a unified Top-Bar `Notifications` inbox jumping straight to unread mentions and meetup invites.
  - **Personal & Adoptable Nicknames on `Take`s and `Session`s:** Any band member or `Commenter` guest can assign, edit in place, or clear a personal nickname on any `Take` or `Session` without altering canonical `Take <NNN>` numbering or requiring folder write permissions, and adopt a collaborator's nickname chip via a 2-step confirmation (`Adopt Nickname`).
  - **Project Band Availability Calendar (`Schedule`), Scheduled Meetups & Google Calendar Invites:** Added a Project-level `Schedule` grid (weekdays horizontally, band members vertically) with 1-tap availability blocks, proportional hour-range slots revealed on hover or long-press, and automatic `N/M` best-day consensus calculation. Band members can schedule single-date Meetups with optional starting times, sending Google Calendar email invites (via incremental `calendar.events` consent) and in-app `Notifications` invites with timestamped two-way RSVP sync (including post-accept `Decline Participation`) and distinct creator `Cancel Meetup` (`MEETUP CANCELLED`) vs. `Delete Meetup…` actions.
  - **Manual Opt-In Mobile OS Notifications (iOS, iPadOS & Android):** Added an explicit `OS Notifications` opt-in toggle inside `Notifications` and `PAIR / CLOUD` settings delivering zero-server device alerts for `@<email>` mentions, Scheduled Meetup invites, and local 2-hour pre-meetup reminders with deep-link tap navigation via native platform background refresh and local scheduling.
- **Cross-Session Mini-Player & Read-Only Google Drive `Viewer` Mode (Cave Recorder Remote):**
  - Added a persistent cross-session `TakeMiniPlayerBar` so `Take` playback continues uninterrupted while navigating across sessions and projects in `TAKES`.
  - Added read-only `Viewer` Google Drive support so listeners invited with view-only access can browse and play shared `Project`s, `Session`s, and `Take`s cleanly with explicit read-only status badges.

### Changed

- **Library-Scoped Cloud Sync Runtime & Streaming File-Slice Transfers (Desktop & Cave Recorder Remote):**
  - Upgraded Google Drive synchronization to a library-scoped runtime with streaming file-slice HTTP transfers, sub-50 ms cooperative cancellation, redirect handling, resilient `404`/`410` resumable transfer recovery, low-disk cleanup, and strict isolation between standalone `CLOUD ONLY` mode and Studio Wi-Fi pairing.
- **Single-Actor Native Mobile Take Player & MP3-First Default (iOS, iPadOS & Android):**
  - Rebuilt the mobile `Take` Player around a unified native playback controller (`AVPlayer` on iOS/iPadOS and `Media3`/`ExoPlayer` on Android) with closed-loop scrubbing, responsive `-15s`/`+15s` jumps, `MP3`-first streaming and download defaults, and automatic quarantine of corrupt cached media blobs.

### Fixed

- **Paired Mobile Cam 02 Missing in Desktop Timeline & Multi-Camera Capture Reliability:**
  - Fixed an issue where a second paired mobile camera (`Cam 02`) could fail to appear in the Desktop Timeline by synchronizing per-peer camera slot and arm state, re-indexing MP4 `moov` metadata for frame-accurate timeline decoding, remapping camera slots cleanly across sessions, and hardening Android Camera2/MediaCodec and iOS capture error handling and honest recording tallies.
- **Unbounded Timeline Waveform Lanes (Removed 8-Lane Cap):**
  - Removed the 8-lane Timeline waveform rendering cap that stretched recorded waveforms across unarmed tracks in sessions with more than 8 armed channels.
- **iOS & Android Take Player Audio Routing, Transport State & Error Surfacing:**
  - Fixed silent playback, playhead drift, and missing error feedback in Cave Recorder Remote on iOS (`AVAudioSession` playback routing, interruption and route-change observers, `AVCaptureSession` isolation, decoupled load/seek epochs, end-of-file replay, and 60 Hz audio-only playhead updates) and Android (audio focus and noisy-output pause handling, clean media lifecycle release, and sticky playback error overlays).
- **iOS App Store Packaging (`ITMS-90562`):**
  - Fixed `CFBundleSupportedPlatforms` metadata stamping in iOS App Store `.ipa` packaging to prevent `ITMS-90562` upload rejections.

## [0.7.4] - 2026-12-03

### Added

- **Multi-Project Cloud Registry & 1-Tap `TAKES` Project Switcher in Cave Recorder Remote (iOS, iPadOS & Android):**
  - Added a persistent Multi-Project Cloud Registry so musicians working across multiple bands or solo ventures can bookmark and switch between Google Drive `Project` folders without overwriting earlier links or re-pasting folder URLs. Existing single-project cloud bindings migrate automatically on launch, while full device credential wipe clears both current and legacy bindings cleanly.
  - Added a top-of-`TAKES` **`PROJECT`** Switcher Bar showing the active `Project` name, tag, origin badge (**`PRIVATE`**, **`SHARED`**, or **`SHARED DRIVE`**), and **`Switch ▾`** / **`Select Cloud Project…`** action, paired with a 1-tap horizontal saved-project chip strip whenever two or more `Project`s are saved.
  - Added the **`CLOUD PROJECTS`** picker sheet (accessible from `TAKES -> Switch ▾`, `TAKES -> STORAGE / MANAGE -> Switch Project…`, and `PAIR / CLOUD -> GOOGLE DRIVE CLOUD SYNC -> Switch Project…`) featuring **`SAVED PROJECTS`** (with cached take counts and non-destructive **`Remove`**), **`DISCOVERED ON GOOGLE DRIVE`** (**`Link & Open`** and **`Refresh`** / **`Scanning…`**), and **`LINK FOLDER URL / ID OR CREATE NEW`** (**`Link Folder`** and **`New Cloud Project`**).
- **Shared Google Drive Auto-Discovery & Incremental `Grant Shared Drive Access…` Upgrade (Desktop & Cave Recorder Remote):**
  - Extended `.caverec_project.json` project discovery across **My Drive** (**`PRIVATE`**), **Shared with me** (**`SHARED`**), and organizational Google Workspace **Shared Drives** (**`SHARED DRIVE`**) with multi-page listing on both Desktop (**`Project`** modal -> **`GOOGLE DRIVE PROJECTS`** -> **`Discover Drive Projects`** with **`Clone & Bind…`** / **`Open`**) and Cave Recorder Remote (**`CLOUD PROJECTS`**).
  - Added 1-click incremental Google OAuth scope upgrade (**`Grant Shared Drive Access…`**, confirming **`ALL DRIVES ENABLED`** once granted) with clean rollback on cancellation or failure, and preserved explicitly granted or configured Drive scopes across Desktop restarts.

### Changed

- **Unified Brand Name (`Cave Recorder Remote` / `Cave Remote`) & `caverec.app` Reverse-DNS App Identifiers:**
  - Renamed the wireless iOS, iPadOS, and Android app from *Cave Companion* to **`Cave Recorder Remote`** (with compact home-screen launcher label **`Cave Remote`**) across Desktop (`REMOTE` workspace header, QR and 6-digit PIN pairing cards, search fields, camera calibration view, and Studio Coach), Mobile onboarding, **`REMOTE UPDATE AVAILABLE`** notices, Stagebox prompts, default paired device and camera names, User Manual, public website, Privacy Policy, and store listings.
  - Unified reverse-DNS identifiers under `caverec.app`: **`app.caverec.daw`** for macOS (`Cave Recorder` `.app`, Mac App Store `.pkg`, and `caverec-cli` microphone permission identity) and **`app.caverec.remote`** for iOS, iPadOS, and Android (`Cave Recorder Remote`), while keeping backward compatibility for legacy OAuth callback schemes, Keychain vault storage, and paired device name upgrades.
- **Three-Store Publishing & Metadata Readiness (Mac App Store, iOS App Store & Google Play):**
  - Aligned App Store and Google Play metadata, `MUSIC` and `PHOTO_AND_VIDEO` category declarations, post-overhaul reviewer evaluation steps (`SAMPLE STUDIO SESSION`, `UNPAIRED SAMPLE`, `REMOTE`), store screenshot asset generation, and initial-release metadata sync checks for `v0.7.4`.

### Fixed

- **Strict Per-Project Cloud Isolation, Per-Folder Pause Checkpoints & Pinned Camera Recording Scope:**
  - Isolated cloud sync manifests, `TAKES` session filtering, camera `.mp4` uploads, per-folder pause checkpoints, and active camera recording targets by `Project` folder so switching between Shared Drive band `Project`s and private solo `Project`s (or moving between Studio Wi-Fi LAN pairing and standalone `CLOUD ONLY` mode) never leaks manifests or media across folders or collides on `Session` numbering.
  - Preserved per-folder cloud verification across cold boots and LAN transitions, guarded against duplicate iOS sync runs, and sanitized manual folder ID probes.

## [0.7.3] - 2026-12-02

### Added

- **Granular & Session-Level Local-Only Offload in Cave Companion (iOS, iPadOS & Android):**
  - Added local-only storage offload actions so musicians can reclaim space on phones and tablets without modifying or deleting files on the Studio Host or Google Drive. Single-format `Take`s present **`Remove from Device`**, while multi-format `Take`s open a **`Remove…`** sheet offering **`Remove Local FLAC`** (keeping `320 kbps MP3` playable), **`Remove Local Video`**, and **`Remove All from Device`**.
  - Added **`Remove Session Downloads…`** inside `TAKES -> STORAGE` with a confirmation dialog (**`Remove from Device`** / **`Keep on Device`**) to clear an entire session's local downloads at once.
  - Offloaded `Take`s remain marked **`UNSYNCED ON DEVICE`** across subsequent `Sync Wi-Fi` and `Sync Cloud` passes until **`Download`** is tapped again, unbacked-up companion camera recordings are protected from accidental local deletion, and offloading the active `Take` cleanly stops playback or falls back from `FLAC` to local `MP3`.
- **Native Per-Take On-Demand `Download FLAC` & `Download Video` Over Studio Wi-Fi & Google Drive:**
  - Added targeted per-`Take` **`Download FLAC`** and **`Download Video`** opt-in actions on `Take` cards and inside `PLAYER` that pull only the requested format over local Studio Wi-Fi (automatically falling back to Google Drive when unreachable) or `CLOUD ONLY` mode without mutating global sync preferences or pulling other `Take`s.
- **Session Name, Session Date (`YYYY-MM-DD`) & Per-Take Recording Start Time (`HH:MM`):**
  - Surfaced structured session dates and 24-hour local recording start times (`Rec HH:MM`) across the `TAKES` header and session pills, every `Take` card metadata line, the docked Mini-Player bar, and the `PLAYER` top bar and switcher card, while preserving session tags in synthesized desktop session titles so distinct sessions in the same `Project` stay identifiable.

### Changed

- **Space-Saving 320 kbps `MP3` Sync Default & Persistent Storage Preferences (Cave Companion):**
  - Changed default Studio Wi-Fi (`Sync Wi-Fi` / `AUTO SYNC`) and Google Drive (`Sync Cloud`) sync behavior to download lightweight `320 kbps MP3` `Print`s out of the box, keeping `24-bit FLAC` `Print`s and `1080p50 MP4` camera angles opt-in per `Take` or globally inside `TAKES -> STORAGE`. Sync and storage cache preferences now persist across app restarts.
- **Zero-Waste Audio-First `PLAYER` & Responsive `Take` Action Strip (iOS, iPadOS & Android):**
  - Omitted the empty `16:9` video monitor and zero-angle camera card in `PLAYER` for audio-only `Take`s, replacing them with a compact **`AUDIO-ONLY TAKE`** strip and active codec badge (`FLAC · 24-BIT LOSSLESS` or `MP3 · 320 KBPS`) above the transport and print controls. `Take`s with remote camera angles that are not yet downloaded locally collapse into a compact one-row **`Download Video`** opt-in card until video is downloaded, and `Take` card action rows wrap cleanly on compact phone screens (`360 dp` Android / `375 pt` iPhone).

### Fixed

- **Deterministic Same-Stem `FLAC` and `MP3` `Print` Identification Across Sync & Playback:**
  - Canonicalized colliding `Print` identifiers commutatively when a `Take` carries both `24-bit FLAC` and `320 kbps MP3` `Print`s sharing the same base filename, keeping format selection, playback, and local offload consistent regardless of Studio Wi-Fi or Google Drive sync order.

## [0.7.2] - 2026-12-01

### Added

- **Unified Cloud Sync Overhaul (Desktop & Cave Companion):**
  - **Resumable Chunked Google Drive Transfers & Top-Deck `Pause`/`Resume` Control:** Rebuilt Desktop Google Drive synchronization with native platform HTTPS transport (including Mac App Store App Sandbox support), persistent resumable chunked uploads and `.part` downloads across app restarts, bounded parallel transfers, automatic `Retry-After` exponential backoff, and mid-transfer OAuth token refresh. Added a constant-width Top-Deck split pill displaying live `UP %`, `DN %`, `PAUSED`, `REC HOLD`, and `BLOCKED` status alongside a 1-click `Pause`/`Resume` keycap that halts transfers immediately when recording starts or when toggled directly.
  - **Live Transfer Queue Popover, Auto-Sync Policy & Inline OAuth Setup:** Added the Desktop `CLOUD` popover with multi-stage progress telemetry, segmented LED transfer bar, live throughput (`MB/s`), `ETA`, active file counters, `RECENT ACTIVITY` history, inline OAuth Client ID setup, and 1-click blocker remediation actions, paired with per-Project Auto-Sync policies (`MANUAL`, `AUTO MIXES` default on cloud-linked projects with post-Take idle sync and detached session-close sync, and `AUTO FULL`).
  - **Selective Desktop Stem Hydration, Directional Overwrite Protection & Guided Conflict Resolution:** Pulling a `MIXES` session onto another computer opens immediately with stereo prints and console state while surfacing a `MIXES ONLY` hydration banner (`Hydrate Session Stems` and per-Take `Hydrate Stems`) that downloads missing multitrack `.wav` stems in the background and attaches live playback lanes and waveforms without reopening the session. Added pre-flight causal lineage guards (`UP TO DATE`, `LOCAL AHEAD`, `CLOUD AHEAD`, `DIVERGED`) preventing accidental overwrites in either direction, content-hash local recording immunity and cross-surface deduplication, and guided `CLOUD CONFLICT` resolution in `SNAPSHOTS` with `Audition / A-B`, `Adopt This Mix`, and `Keep Current & Dismiss`.
  - **Cave Companion Standalone `CLOUD ONLY` Mode & Project Picker (iOS, iPadOS & Android):** Added direct Google Drive sign-in from `PAIR` and `TAKES`, a dedicated Google Drive Connection sheet with 1-tap discovered Project selection, Drive URL and `caverec://project/` link pasting, `Sign Out`, `Unlink Folder`, and custom OAuth Client ID setup, plus standalone `CLOUD ONLY` access to `TAKES` and `PLAYER` (with remote playback, star ratings, Take renaming, and live top-bar `Pause`/`Resume` controls) without requiring prior studio Wi-Fi pairing.
  - **`caverec-cli session cloud-sync` Parity:** Expanded `caverec-cli session cloud-sync` across `status`, `push`, `pull`, `hydrate`, `pause`, `resume`, `cancel`, `history`, `lock-status`, and `conflicts` with `--mode mixes|full`, `--target session|take|library`, and directional safety guards.
- **Instant Companion Take Player, Inline `TAKES` Mini-Player & Per-Take Hydration UX (iOS, iPadOS & Android):**
  - **Inline `TAKES` Playback & Sticky Mini-Player:** Tapping Play on a locally available `Take` card in `TAKES` gives immediate `STARTING` -> `PLAYING` feedback and plays audio inline with a docked Mini-Player bar showing the `Take` title, active `FLAC 24-BIT` or `MP3 320` codec badge, live timecode, `-15s` jump-back, `PLAY / PAUSE`, and one-tap expansion to full `PLAYER`, switching cleanly between `Take`s with simultaneous `STOPPING` and `STARTING` feedback and no cascading command backlog.
  - **Transport `-15s` / `+15s` Skip Controls, Non-Blocking Scrubbing & Fast FLAC/MP3 Seeking:** Added `-15s` and `+15s` skip buttons to `PLAYER` alongside `START` and `PLAY / PAUSE`, non-blocking coalesced timeline scrubbing with keyframe-snapped preview and frame-accurate release, embedded seek tables in newly exported 24-bit `.flac` mixes, fast constant-bitrate 320 kbps `.mp3` seeking, and a 15-second playback back-buffer for instant backward jumps.
  - **Clear Codec Badges & Truthful Per-Take Hydration Status:** Displayed explicit `FLAC · 24-BIT LOSSLESS` vs. `MP3 · 320 KBPS` badges across the `PLAYER` viewport, Mini-Player, and audio print selector, alongside truthful per-Take `ON DEVICE`, `IN CLOUD`, `ON STUDIO WI-FI`, live `DOWNLOADING %`, and `OFFLINE · NOT ON DEVICE` residency badges. Tapping Play on an uncached `Take` never silently plays empty audio or triggers hidden downloads, highlighting `Download` (`Download Audio` / `Download FLAC`) instead.
- **Desktop Host Version Check & Upgrade Popover in Cave Companion:**
  - Broadcasts the Cave Recorder desktop version during local studio discovery and pairing exchanges and shows a non-blocking `COMPANION UPDATE AVAILABLE` popover in Cave Companion when paired with or reconnecting to a newer desktop host version, comparing both versions with a single `Got It` dismiss action while continuing to list both versions in `STUDIO LINK DIAGNOSTICS`.

### Fixed

- **Android Edge-to-Edge Full-Screen Display Polish:** Removed an unintended system action bar overlay on Android so Cave Companion renders cleanly edge-to-edge across phones and tablets, and guarded retired local-network worker ticks during shutdown.

## [0.7.1] - 2026-11-26

### Changed

- **Non-Blocking Desktop & Cave Companion Responsiveness:**
  - Moved heavy audio restoration, `Take` splitting, Studio Sampler file loading and waveform decoding, plugin scanning, and Google Drive sync operations onto background workers off the main UI thread so faders, meters, and transport remain responsive at `60 Hz` across Desktop and Cave Companion (iOS, iPadOS, and Android).
  - Hardened live `caverec-cli` and Studio Sampler remote operations to execute asynchronously without pausing console metering or playback controls.
- **Hard Real-Time Audio & Hardware Controller Reliability:**
  - Replaced blocking synchronization along the hardware pad controller transport with non-blocking real-time message passing and hardened underrun telemetry reporting.
  - Reclaimed retired audio buffers and stopped voices off the real-time audio path to eliminate dropout hazards during long multitrack tracking and overdub sessions.

### Fixed

- **Offline `SAMPLE STUDIO SESSION` Stagebox Hydration in Cave Companion:**
  - Hydrated the full wireless `STAGEBOX` mixer (`MY MONITOR` and `FULL MIXER`) inside Cave Companion's built-in unpaired `SAMPLE STUDIO SESSION` so musicians and engineers can explore all stagebox faders, monitor sends, EQ, and dynamics controls before pairing with a studio desk.
- **Transactional `Take` Repair, Session Switching & Cloud Sync Resilience:**
  - Strengthened atomic save and rollback safeguards across non-destructive `Take` repair, `Take` splitting, session switching, and Google Drive write-lease recovery so interrupted operations leave active sessions and `Take` manifests intact.

## [0.7.0] - 2026-11-26

### Added

- **Full-Featured Stagebox Mixer, 4-Domain Routing Matrix, 55-FX Rack & Companion `MY MONITOR`:**
  - **Desktop `STAGEBOX` Workspace (`Cmd/Ctrl+9`):** Promotes hardware OSC stagebox control into a full 4-tab live-room mixer (`1. MIXER`, `2. ROUTING`, `3. FX RACK`, `4. SCENES & SETUP`) for `X-Air` (`XR18`, `MR18`, `X18`, `XR16`, `XR12`, including revision-suffixed `XR18V2` / `V2`-series models) and `X32` stageboxes over Ethernet. Includes `16` channel strips, `6` monitor buses (`BUS 1..6`, with stereo linking), `4` FX return slots, `4` Mute Groups, `Auto-Mix`, `Sends on Faders`, `Solo / Phones` (`CLEAR SOLO`, `DIM`, `MONO`, `PFL`/`AFL`), and direct `SBX` quick-jump controls alongside the Master Bus **`[HW OUT]` / `[TAPE]`** toggle.
  - **Hardware Channel/Bus DSP, 31-Band GEQ, 100-Bin RTA & 55-Algorithm FX Rack:** Adjust hardware preamps (`-12.0..+60.0 dB` with `600 ms` hold-to-toggle `+48V` safety interlock), gates, compressors, 4-band channel PEQ, 6-band bus PEQ, and `31-Band GEQ` overlaid with a live `100-bin RTA`, plus `4` hardware FX rack slots covering `55` built-in studio reverb, delay, modulation, and dynamics algorithms for zero-latency tracking monitoring.
  - **4-Domain 2D Routing Matrix, `Virtual Soundcheck` & Dual Scene Sync:** Visual 2D patchbay spanning `USB Sends (1-18)`, `Channel Inputs & Virtual Soundcheck`, `Analog Outputs` (with one-click `USB -> Aux -> Main L/R` stereo return routing and speaker-safe `HW AUX RTN` and `HW MAIN L/R` faders and mutes), and `Ultranet P16`, paired with a live `MONITOR / PA DSP - USB REC RAW` safety badge, one-click `1:1 RAW ANALOG` vs. `VIRTUAL SOUNDCHECK` switching, and per-session Stagebox Scene capture and speaker-safe ramped push (`CAPTURE HARDWARE -> SESSION`, `PUSH SCENE -> HARDWARE`, opt-in `APPLY +48V`).
  - **Cave Companion `MY MONITOR` & PIN-Lockable `FULL MIXER` (`MIXER LOCK`):** Musicians adjust their own stagebox monitor bus (`MY MONITOR`, `MORE ME`, `MY BUS MASTER`, `LINE-CHK`) from iOS, iPadOS, and Android phones or tablets while the engineer accesses full stagebox DSP, `Virtual Soundcheck`, and `Mute Groups` with optional single-device `MIXER LOCK` (`LOCK ENGINEER VIEW TO ONE COMPANION`).
- **Studio Sampler, Automatic Transient Slicing & Direct Console Resampling:**
  - **6th Groovebox Voice Archetype (`STUDIO SAMPLER` / `SMP`):** Extended the 16-voice Groovebox kit pool with a sample playback and shaping engine supporting five playback modes (`ONE-SHOT`, `GATE HOLD`, `LOOP FWD`, `PING-PONG`, and `SLICE-LOCK`), per-step reverse locks, chromatic keyboard and sequencer play with glide, 8 standardized macros (`Pitch`, `Start / Slice`, `Length`, `Attack`, `Decay / Rel`, `Filter / Tune`, `Reso / Fdbk`, `Grit / Crush`), switchable Bipolar `DJ FILTER` (`LP <-> HP`) and Tuned `COMB RES` resonator, vintage preamp drive and progressive bit/sample-rate reduction, equal-power loop crossfades down to micro-grain windows, and a per-voice tempo-synced or free-running assignable `LFO` (`SINE`, `TRI`, `EXP`, `SAW`, `S&H`).
  - **Automatic Transient Slicing, Grid & Live Pad Chopping:** Added a noise-robust spectral transient auto-slicer tuned for rehearsal-room stems and bleeding mics (interactive `Sensitivity` `0–100%` and `Min Slice ms` controls with onset-foot backtracking and zero-crossing snap), alongside `GRID` (`2..64` divisions) and `LIVE PAD` manual chopping. Apply up to 64 slices non-destructively in one undoable action via **`[APPLY TO KIT]`** (up to 16 pads with selectable mutual choke group and opt-in **`[+SEQUENCE]`** micro-nudged pattern placement) or **`[APPLY TO TRACK]`** (`SLICE-LOCK` on a single lane with one-click **`[LINEAR LOCKS]`** and **`[RANDOM LOCKS]`** parameter-lock generators).
  - **Direct Timeline `Range` Import, Live Console Resampling & Reversible `SAMPLE HISTORY`:** Import any active `Take` loop or `Range` directly from the Timeline (**`[-> SAMPLER]`**, choosing fast `DRY PASS` stem extraction or offline `POST-FX` rendered bounce) or resample live from any Track (`1..32`), Subgroup (`1..16`), Aux Return (`1..8`), Master Bus, or hardware input (`PRE-FX`, `POST-FX`, or `POST-FDR` taps with `THRESHOLD` `10 ms` pre-roll, `BAR SYNC` `1..16` bars, or `MANUAL` trigger) without cluttering `Take` or `Pass` lists. Offline **`[CROP]`**, **`[NORM]`**, **`[REVERSE]`**, transient-preserving **`[COMMIT STRETCH]`** BPM time-stretch/pitch-shift, and **`[COMMIT FX BOUNCE]`** keep active WAV generations in `<SessionFolder>/samples/` while preserving prior generations in reversible **`SAMPLE HISTORY`** with explicit **`[TRIM HISTORY]`** (retains latest 3 prior generations) and **`[EMPTY TRASH]`** cleanup plus an automatic history-size alert banner.
  - **Desktop `SAMPLER` Workspace, Cave Companion Mobile `SAMPLER` & Hardware `SAMPLING`:** Added the dedicated **`SAMPLER`** view to the Desktop `GROOVEBOX` workspace (`SEQUENCER | SYNTH & SCOPE | SAMPLER | ARRANGER`) with live waveform/slice playhead and a split zero-crossing boundary zoom lens, added adaptive wireless **`SAMPLER`** workspaces across Android and iOS Cave Companion (`GROOVEBOX -> SAMPLER`, dual-pane on tablets and 3-page `WAVE & SLICE`, `CHOP PADS`, and `MANGLE & BOUNCE` on phones), and integrated the 4-tab **`SAMPLING`** (`RECORD | EDIT | SLICE | ZONE`) workspace and live pad chopping on the hardware controller.
- **Tactile Dual-Screen Hardware Pad & Console Controller Integration:**
  - **Dual-Personality `[DRUM STUDIO]` + `[CONSOLE DAW REMOTE]` Workflow:** Added native support for dual-screen (`480x272`) 16-pad USB hardware studio controllers across two operating modes switched via `SHIFT + CHANNEL` or `SHIFT + PLUG-IN`, with distinct visual framing and strict recording color separation (Electric Cyan for Drum/Bass Pattern Overdub vs. Crimson exclusively for Disk `Take` and `Overdub Pass` recording).
  - **`[DRUM STUDIO]` Performance Surface & Sub-4 ms Real-Time Pad Pipeline:** Delivers sub-4 ms velocity- and pressure-sensitive pad triggering with hardware-timestamped sample-accurate scheduling across `PAD MODE` (`FIXED VEL` and `16 VELOCITIES`), `KEYBOARD` chromatic and scale melodic play, bottom-to-top `STEP MODE` with per-step parameter-lock editing, pressure-modulated `NOTE REPEAT`, melodic `ARP`, `ALL + NOTE REPEAT` Beat-Repeat performance pads (`1/4`..`1/32`, `REV GRAIN`, `TAPE STOP`), pattern overdub (`[● PAT OVR]`), rolling `ERASE` / `REPLACE`, dedicated 8-button Edit cluster (`COPY`, `PASTE`, `NOTE`, `NUDGE`, `UNDO`, `REDO`, `QUANTIZE`, `CLEAR`), 8 capacitive touch-sensitive endless encoders with `CLEAR + Touch` reset, `16`-LED stereo meters, and `30`-LED Jog Wheel ring.
  - **`[CONSOLE DAW REMOTE]` Mixing, Stagebox Preamps, Processors & Hosted Plugins:** Uses the dual high-contrast hardware displays and 8 encoders as a banked studio control surface across Tracks `1–32`, Subgroups `1–16`, Aux Returns `1–8`, and Master Bus with live Peak/RMS/GR metering, 1:1 physical encoder alignment (`AUX SENDS` `E1..E8`), an 8-channel `STAGEBOX PREAMPS & +48V` flip (`600 ms` hold-to-toggle `+48V` safety interlock and Polarity `Ø`), live response curves and parameter banks for built-in console `Processor`s and hosted `CLAP` / `AU` `Plugin`s, 16-pad `Ranges`/Cycle Loops, Cue Markers, and `PassLane` comping, `Snapshot` A/B recall, `60 Hz` Jog timeline scrubbing, guarded Disk `Take` / `Overdub Pass` transport, and one-button 30-minute retroactive RAM capture.
  - **Standalone Companion Surface Daemon (`encdr-daemon`):** Ships the hardware controller bridge as an independent GPL-3.0 companion surface daemon outside the core desktop app with automatic local socket discovery, clean disconnect recovery, and no stuck notes or orphaned undo gestures on unplug or mode switches.
- **Cave Recorder CLI (`caverec-cli`), Headless Studio RPC (`caverec-headless`), Python Client & 6 Studio Engineering Skills:**
  - **Command-Line Studio Controller & Offline Headless Engine:** Added `caverec-cli` for scriptable control of live **Cave Recorder** desktop sessions and faster-than-real-time offline processing via `caverec-headless serve`, spanning `session`, `take`, `pass`, `transport`, `strip`, `bus`, `rack`, `plugin`, `marker`, `range`, `phase`, `amp`, `surgery`, `drum`, `bass`, `sampler`, `stagebox`, `history`, `snapshot`, `state`, `meter`, `probe`, `bounce`, and `export`, alongside `batch`, `stream`, and POSIX FIFO `bridge` modes.
  - **Sample-Clocked Multi-Point Metering & Signal Probing:** Added synchronized signal probing across up to 4 audio graph points (live or offline) with acoustic pre-filters, `--where` condition filtering, bucket and contiguous-event grouping, ITU-R BS.1770-4 loudness/spectral/dual-probe phase metrics, and bounded `.wav` / `.f32le` / JSON output.
  - **Zero-Dependency Python Client & 6 Embedded Studio Engineering Skills:** Ships `extras/python/caverec.py` plus 6 embedded Studio Engineering Skills (`session-assistant`, `tracking-and-restoration`, `mix-console-engineer`, `groove-and-sampler-producer`, `stagebox-live-engineer`, and `mastering-and-delivery`) installable via `caverec-cli skills install`, `caverec-cli setup-path`, or the Desktop **`INSTALL CAVEREC-CLI & STUDIO SKILLS...`** action.
- **Three-Store Product, Sandbox & Unpaired Exploration Readiness:**
  - **Mac App Store App Sandbox & Persistent Folder Access:** Added full macOS App Sandbox compatibility with Security-Scoped Bookmarks for persistent access to custom Session Libraries and external Sessions across restarts, plus out-of-process macOS Audio Unit (`AU`) plugin hosting.
  - **Bundled `SAMPLE STUDIO SESSION` (`UNPAIRED SAMPLE`) in Cave Companion:** Added a built-in 48 kHz multi-angle studio session so musicians can explore all Cave Companion tabs (`TRANSPORT`, `MIXER`/`CONSOLE`, `STAGEBOX`, `GROOVEBOX`, `CAMERA`, `TAKES`, `PLAYER`) before pairing with a desktop studio computer, clearly marked by an **`UNPAIRED SAMPLE`** badge with one-tap exit.
  - **Automatic Bonjour Wi-Fi Discovery (`_caverec._udp`) & Android API 36 / 16 KB Compatibility:** Advertises Cave Recorder Desktop over Bonjour (`_caverec._udp`) alongside UDP LAN discovery so iOS, iPadOS, and Android companions discover the studio computer automatically without manual IP entry, and updates Android native builds for API 36 and 16 KB ELF page-size support.

### Changed

- **Unified 4-Surface Studio UX, Plain Studio Language & Contextual Discoverability:**
  - **Plain-English Top Studio Deck & Workspace Bar:** Updated Desktop workspace navigation to **`TIMELINE` (`⌘1`)**, **`MIXER` (`⌘2`, default landing tab for `0`-Take sessions)**, **`CHANNEL STRIP` (`⌘3`)**, **`MARKERS` (`⌘4`)**, **`TAKES` (`⌘5`)**, **`GROOVEBOX` (`⌘6`)**, and **`PLUGINS` (`⌘7`)**, moved **`KEYMAP` (`⌘8`)** to Top Deck Row 1 Right alongside **`[AUDIO SETTINGS]`** and **`[?]` Studio Coach**, and standardized Row 2 Right peripheral pills to **`STAGEBOX` (`⌘9`)**, **`REMOTE` (`⌘0`)**, **`CONTROLLER`**, **`MIDI`**, **`CAMERA`**, **`LATENCY`**, and **`LOW-LATENCY`**.
  - **Plain Studio Words & `[M] [S] [R]` Solo Gold Parity Across All 4 Surfaces:** Replaced cryptic touring and developer shorthand across Desktop, Phone, Tablet, and Dual-Screen Hardware Controller (`OVERDUB`, `SENDS ON FADERS` / `BUS SENDS` / `AUX SENDS`, `SIDECHAIN` / `SIDECHAIN LISTEN`, `POST`, `ARCHIVE` / `ARCHIVED`, `SAMPLE HISTORY`, `MY MONITOR` / `FULL MIXER` / `MIXER LOCK`, `POLARITY MAX`, `MONITOR:`, `LOCK PLAYHEAD`, `PREAMP`, `START`, `Download`, `Remove Local Video`, and `[+ ADD PROCESSOR ▾]`), standardized `[M] [S] [R]` (`Mute Amber`, `Solo Gold`, `Record Crimson`) ordering and polarity on every surface, aligned dual `480x272` controller screens 1:1 with the 8 physical encoders, and unified design tokens across Desktop, iOS, Android, and Hardware.
  - **Studio Coach (`[?]`), `450 ms` Hover Tooltips, Inline Rename & Top-Deck Async Job Bar:** Added the toggleable **`[?]` Studio Coach** readout bar (`?` key), `450 ms` hover micro-tooltips across controls, direct inline click/double-click renaming on Takes, Sessions, Snapshots, Markers, Ranges, and Strips, streamlined 4-button `TAKES` rows (`[Load] [Rename] [Export…] [⋯]`), a global **`SOLO (N) · CLEAR`** button, global **`READ-ONLY PREVIEW`** and **`AUDITIONING SNAP`** banners, and a Top-Deck **Active Background Job Progress + `[✕ Cancel]`** bar for bounces, exports, and training jobs.

### Fixed

- **Persistent Live Monitoring Latency Warning Preferences:** Persisted **`Dismiss`**, **`Low-Latency Mode`**, and **`Hardware Direct Monitoring`** choices from the Live Monitoring Latency Warning in device settings so selected monitoring workflows persist across sessions and restarts without re-prompting.

## [0.6.1] - 2026-11-22

### Added

- **5th Virtual Analog Drum Machine Voice Archetype: `ANALOG BASS` Monophonic Synthesizer (`dev-6q3`):**
  - **Hybrid Virtual Analog Monophonic Bass Engine:** Added `ANALOG BASS` (`BASS` / `BAS`, Analog Violet) as the fifth voice synthesis archetype in the 16-voice Drum Machine kit pool, combining a continuously variable sawtooth-to-pulse primary oscillator, phase-locked `-1 oct` flip-flop sub-oscillator with dual-oscillator beat warmth, a resonant 4-pole transistor ladder and passband-compensated OTA filter (`Topology` morph with `24 Hz` sub-coupling weight), exponential RC filter and amplifier envelopes (`Retrig`, `Legato`, and `Gate Sustain`), analog accent punch, pre/post-filter harmonic drive and feedback, portamento/slide (`Slide Only` or `Always`), and choke-group support across 8 standardized sweet-spot macros (`Waveform`, `Sub / Beat`, `Cutoff`, `Resonance`, `Env Mod`, `Decay`, `Drive / Fdbk`, `Topology`).
  - **Live Chromatic MIDI Keyboard Play & Triggered Storage-CRT Scope:** Play focused `ANALOG BASS` voices chromatically across an 8-note last-note-priority key stack from an external MIDI keyboard (`MIDI: CHRM` suppresses drum-pad slot triggers on overlapping keys, while `MIDI: PAD` restores single-note pad triggering), inspect waveform, filter resonance, and asymmetric drive live on the Triggered Storage-CRT oscilloscope with dual `Cutoff x Resonance` and `Env Mod x Drive / Fdbk` XY reticles, and route any bass lane out to its own Console channel strip for EQ, compression, and sidechain processing.
- **Melodic `[2D | NOTE | VEL]` Groove Sequencer & Bass Voice Setup Strip (`dev-6q3`):**
  - **Desktop Melodic Step Grid, Tie Bridges & Step-Drag Modes:** Extended `ANALOG BASS` sequencer rows with centered chromatic 12-TET note readouts (`C2`, `Eb2`, `F#1`), horizontal Tie Bridge bars across swung and micro-nudged steps, step-level `TIE` and `NOTE` inspector controls (vertical drag plus right-click note-name or MIDI-number entry), and a **`[2D | NOTE | VEL]`** step-drag mode selector (`2D` for axis-locked vertical chromatic pitch drag with `Shift` octave jumps, horizontal sustained Tie-chain painting, and `Alt/Cmd` velocity, `NOTE` for pure vertical pitch drag with Tie painting locked off, and `VEL` for pure vertical velocity sculpting).
  - **Contextual Bass Voice Setup Strip:** Added a dedicated `ROOT`, `FINE` (`-100..+100 ct`), `GLIDE` (`0..500 ms`), `G-MODE` (`G: SLIDE` / `G: ALWAYS`), `ENV` (`RETRG` / `LEGTO` / `GATE`), and `MIDI` (`CHRM` / `PAD`) setup strip inside both the `SEQUENCER` Quick Synth bay and `SYNTH & SCOPE` view whenever an `ANALOG BASS` slot is selected, enabling direct live bassline sequencing alongside polymetric drum patterns.
- **Cave Companion Mobile Melodic UI, `ACID & FUNK` Factory Kit & Bass Starter Grooves (`dev-6q3`):**
  - **Zero-Scroll Android & iOS Melodic Bass Controls:** Extended the wireless Cave Companion `DRUMS` tab over studio Wi-Fi with chromatic note readouts, horizontal Tie Bridge bars, touch `[2D | NOTE | VEL]` step drag, chromatic note/octave touch picker and numeric keypad entry in the step articulation bar, and in-dock archetype switching plus Bass Setup controls across all phone and tablet layouts without vertical scrolling.
  - **13th Factory Kit (`ACID & FUNK`) & 21 Starter Grooves (`ACID SQUELCH` & `FUNK POCKET`):** Completed the symmetric `[METRONOME] + [POCKET (6) | CLUB (6)]` factory suite with the 6th `CLUB` kit **`ACID & FUNK`** featuring dual pre-voiced `ANALOG BASS` lanes (`LADDER FUNK` and `ACID SQUELCH`), upgraded `STUDIO ANALOG` and `SOUL POCKET` with ready-to-play `ANALOG BASS` lanes, and added the **`ACID SQUELCH`** (`CLUB`) and **`FUNK POCKET`** (`POCKET`) melodic bassline starter grooves showcasing chromatic pitch, ties, slides, and accents.

## [0.6.0] - 2026-11-22

### Added

- **Virtual Analog Drum Machine, 12-Kit `[METRONOME] + [POCKET | CLUB]` Factory Suite, Polymetric Step & Scene Sequencer & Cave Companion `DRUMS` Remote (`dev-drh`, `dev-6tn`, `dev-w6p`):**
  - **4-Archetype Synthesized Drum Voices & 16-Voice Kit Pool:** Added a native 16-voice analog-modeled drum synthesizer built around four physical voice engines (`MEMBRANE & SUB` coupled Bridged-T / limit-cycle kick & tom core, `SNARE & CLAP` dual-shell resonator with sympathetic snare-wire rattle and continuous 1–5 pulse clap bursts, `METALLIC MATRIX` 6-oscillator inharmonic asymmetric-pulse hi-hat/cymbal/cowbell engine with a steep `24 dB/oct` sizzle high-pass filter, and `MODAL & IMPACT` dual-resonator wood/bell/percussion engine), each controlled by a standardized `2x4` bank of 8 sweet-spot macros and dynamic velocity-scaled choke groups (`1..4`).
  - **Expanded 12-Kit Factory Suite & `[METRONOME] + [POCKET | CLUB]` 2-Bank Selector (`dev-6tn`, `dev-w6p`):** Added a pinned leftmost 4-track woody studio **`METRONOME`** kit (four phase-reset modal wood-block voices with Master Glue Bus bypassed, automatic `FREE` pulse seeding on empty patterns, and seven meter grooves: `FREE`, `4/4`, `3/4`, `5/4`, `6/4`, `7/4`, and Jazz `2 & 4`) alongside a zero-scroll **`[POCKET | CLUB]`** 2-bank selector spanning 12 non-destructive factory kits and 19 opt-in `[+GROOVE]` starter grooves across Desktop and Cave Companion Mobile (`POCKET` bank: `STUDIO ANALOG`, `DESERT ROCK` with `DESERT SLOUCH` and `TRIBAL TOMS`, `SOUL POCKET`, `BOOM BAP`, `MOTORIK DRY`, and `MODAL METALLURGY`; `CLUB` bank: `TECHNO PUNCH`, `DEEP SUB ELECTRO`, `BREAKS 174`, `HALFTIME SUB`, and `PSY MATRIX`).
  - **Triggered Storage-CRT Oscilloscope & Shared Master Glue Bus (`SYNTH & SCOPE`):** Added the dedicated `DRUM MACHINE` workspace (`SEQUENCER`, `SYNTH & SCOPE`, and `ARRANGER` views) featuring a logarithmic-time Triggered Storage-CRT oscilloscope with 3-hit phosphor persistence, archetype-specific overlays, draggable XY control reticles, an asymmetric Swing-VCA transfer visualizer, and a shared stereo Master Drum Glue Bus (VCA Glue Compressor with `20–150 Hz` sidechain HPF, `2:1` / `4:1` / `Slam` ratios, parallel `Glue Mix`, and top-down amber `GR` meter, followed by a `4x` oversampled asymmetric soft clipper).
  - **Polymetric Step & Scene Sequencer with Live Performance Controls:** Added 64 pattern slots (`Bank A..D x 01..16`, `1..=64` steps, per-voice polymeter and polyrhythm clock ratios, `50.0%..75.0%` Swing in `0.1%` increments across `1/4`, `1/8`, `1/16`, `1/32` divisions), 16 chained Scene slots with phase-locked Direct Phase / Next Beat / Next Bar live jumping, per-step velocity, Accent, percussion one-shot Gate (`5..1600%`), micro-nudge, Flam/Sub-Retrig ratchets, conditional triggers, Slide, Triggerless Locks (`◇`), and per-step Parameter Locks (`P-Locks`) with non-destructive `[SELECT]` / `[P-LOCK]` inspection, continuous thin-line playhead with `[|<]` Return-to-Zero, `[STASH KIT]` / `[RELOAD KIT]`, `[CTRL ALL]`, 4-scene `MORPH` crossfader, momentary `[FILL]`, and Slip-Mode Beat-Repeat (`1/4`..`1/64` live voice retriggering plus `RevGrain` and `TapeStop`).
  - **Pre-Tape Drum Stem Recording, Individual Voice Breakouts & Cave Companion `DRUMS` Tablet/Phone Remote:** Added bidirectional tempo and transport coupling with the studio MIDI Sync & Looper Bridge (rolling live in Rehearsal Jam mode into the 30-minute stereo retroactive RAM memory, punching into `Take` recording on Beat 1, and isolating recorded `Pass` stems during disarmed playback), per-voice console channel stem breakouts (routing individual drum voices into dedicated console strips for EQ, compression, sidechain, and post-tape Aux sends), and a wireless **`DRUMS`** remote tab on Android tablets/phones and iPad/iPhone over UDP `:48048` featuring `SEQ + SYNTH`, `16 PADS` (Y-axis velocity), `ARRANGER`, `[IMMERSV]` fullscreen mode, and a touch step articulation bar.
- **Dedicated Top-Deck `[COMPANION]` Pairing Workspace & 1-Tap LAN Approval (`dev-nnm`):**
  - **Top-Deck `[COMPANION]` Status Pill & Workspace (`CMD/CTRL+9`):** Promoted wireless Cave Companion setup out of `CAM SYNC` into its own Top-Deck **`[COMPANION]`** status pill and full workspace view showing paired devices, connection health, and pairing credentials at a glance.
  - **Automatic Studio LAN Discovery & 1-Tap LAN Approval (`MATCH CODE`):** Companion devices automatically discover Cave Recorder Desktop over studio Wi-Fi and request pairing with a 6-digit Numeric Comparison **`MATCH CODE`** displayed simultaneously on the requesting device and the desktop approval banner so the studio engineer confirms and approves in one click.
  - **Tablet Side-by-Side `PAIR` View & QR Auto-Zoom:** Added an anti-bloom autofocus/auto-exposure QR scanner with automatic optical zoom and a 2-column Side-by-Side **`PAIR`** layout on Android tablets and iPads alongside manual 6-digit Studio PIN fallback.
- **Mobile `MIXER` Studio Transport Strip (`dev-n0v`):**
  - Added a pinned **`[RTZ, PLAY/PAUSE, STOP, REC]`** studio transport bar directly to the Mobile **`MIXER`** Top Deck on Android and iOS so musicians can return to zero, audition takes, stop, and punch recordings without leaving the wireless mixing console.
- **Sample-Locked MIDI Clock / Transport Sync, Gridless Looper Bridge & Pre-Tape Virtual Instrument Hosting (`dev-f87`):**
  - **Bidirectional Sample-Locked MIDI Clock & Transport Sync (`[MIDI SYNC]` Modal):** Added a Top-Deck **`[MIDI SYNC]`** control opening the studio MIDI Sync modal with sample-accurate `24 PPQN` MIDI Clock (`0xF8`) and Transport (`Start` / `Continue` / `Stop`) output across macOS CoreMIDI, Linux ALSA Sequencer, and Windows high-resolution MIDI, stateful 5-pin DIN collision protection, automatic pre-roll so Beat 1 lands cleanly on sample `0` with zero transient chopping, and `[MIDI LEARN]` footswitch assignment.
  - **Gridless Floor-Looper Sync Bridge, 4-Tap Tap-Tempo & `AUTO-REC ON BEAT 1`:** Captures drift-free rational loop spans directly from live floor-looper stomps or 4-tap Tap-Tempo count-in (muting outbound clock pulses during freeform loop capture so external loopers stay free of pitch warble, while sending Beat-4 warmup pulses ahead of Beat 1), beat-quantized `[0.5x]` / `[2.0x]` tempo scaling, **`AUTO-REC ON BEAT 1`** recording punch, and 1-click Hardware Synth / Looper Delay Compensation calibration stored in microseconds so external sample-rate changes preserve acoustic alignment.
  - **Pre-Tape CLAP & macOS Audio Unit (`AU`) Virtual Instrument Hosting (`[INST]` & `[GUI]`):** Extended the channel strip Input Routing Overlay to **`[MONO] | [STEREO] | [INSTRUMENT]`**, repurposed Zone-2 strip controls to **`[INST]`**, **`[GUI]`**, and live MIDI activity telemetry on instrument strips, added an `INSTRUMENTS` filter in the `PLUGINS` catalog, per-strip MIDI input port and channel filtering, graceful automatic idle sleep (`0%` CPU after voice tails decay to silence), and pre-tape recording directly to 32-bit float BWF `.wav` `Pass` stems (`rec/*.wav`) with true stereo 30-minute retroactive memory and `Pass` playback isolation.
- **Native Tempo-Synced `Aux 2` Stereo Delay & 4-Mode Studio Modulation Suite (`dev-7n4`):**
  - **18 Musical Note Subdivisions (`1/64` to `4BAR`) for `Aux 2` Stereo Delay:** Added **`[SYNC]`** tempo-locking across `Capstan Tape`, `BBD Analog`, and `Pristine Digital` delay modes (straight, dotted, and triplet subdivisions, defaulting to `1/8D` with a `120 BPM` fallback before live tempo is locked), smooth analog capstan/BBD pitch glide on live tempo or `[0.5x]`/`[2.0x]` shifts, independent Right-channel subdivision (`R.DV`) in `Pristine Digital` for polyrhythmic stereo echoes, an explicit `600 ms` physical horizon indicator in `BBD Analog`, and beat-grid markers on the delay tap visualizer.
  - **4-Mode Studio Modulation LFO Sync & Clickless Phase-Lock (`[LCK]`):** Added **`[SYNC]`** tempo-locked LFO subdivisions (`16T` to `4BAR`, defaulting to `1/2`) and clickless proportional downbeat phase-locking (**`[LCK]`**) across **Through-Zero Flanger**, **Dimension Chorus**, **Optical Phaser**, and **Harmonic Tremolo**, with downbeat anchor markers on the modulation scope and lossless return to free-running `Hz` / `ms` settings when `[SYNC]` is turned off.

### Changed

- **Format-Agnostic `PLUGIN` Slot Terminology & Side-by-Side Plugin Picker (`dev-uch`):** Unified external effect and instrument slot pickers, inspector headers, GUI launch buttons, search bars, Ghost Slot banners, and undo history labels around format-agnostic **`PLUGIN`** terminology (reserving `[CLAP]` and `[AU]` strictly for per-plugin badges, catalog filters, and format-specific disk actions), paired with a side-by-side slot picker catalog.
- **True Stereo 30-Minute Retroactive RAM Capture (`dev-f87`):** Extended the 30-minute rolling RAM capture memory to record full 2-channel stereo audio for both stereo-linked hardware inputs and stereo virtual instruments, while keeping mono tracks single-channel and releasing unused RAM for sleeping instruments.
- **Workspace-Wide Continuous Slider & Rotary Knob Precision (`dev-drh`):** Standardized logarithmic slider response on wide-range controls, immediate `Double-Click` and `Alt+Click` unity/default reset on sliders and knobs, `Right-Click` numeric keyboard entry, and tenth-percent (`0.1%`) readout precision during live drags.

### Fixed

- **Unarmed Local Camera Hardware Power-Off & `CAM MON` / `ARMED` / `REC (LIVE)` Privacy Indicator (`dev-4wz`):** Powered off local desktop camera streams immediately whenever camera capture is unarmed so camera indicator LEDs stay dark until needed, and added a live **`CAM MON` / `CAM ARMED` / `CAM REC (LIVE)`** privacy indicator in the Top Deck.
- **Timeline Playhead Visibility After Double-Stop `RTZ` (`dev-1ms`):** Fixed an issue where pressing `STOP` twice to return to zero (`RTZ`) and starting playback left the timeline playhead hidden until the view was manually zoomed or scrolled.
- **Unique Per-Device Companion Pairing & Multi-Device Continuity (`dev-57r`):** Gave each Cave Companion installation a unique cryptographic pairing identity with clean sequence resets on re-pairing so multiple phones and tablets connect simultaneously without colliding, standardized device-neutral `COMPANION` chrome, and added an explicit syncing state while Drum Machine banks hydrate.
- **Zero-Scroll Exact-Fit Mobile `DRUMS` Viewport Banking (`dev-820`):** Disabled vertical scrolling and overscroll across the Android and iOS `DRUMS` views with dynamic exact-fit voice, pad, and scene banking across all phone and tablet screen geometries.
- **Android Auto-Rotation View & Media Continuity (`dev-brs`):** Preserved the active Cave Companion workspace tab, selection state, and live camera/player surfaces across Android portrait/landscape auto-rotation.
- **Coupled Master Playback `STOP` & `RTZ` Drum Transport Control (`dev-gtm`):** Fixed a transport lockout where pressing `STOP` or `[|<]` Return-to-Zero during coupled Master DAW playback failed to halt or re-anchor the Drum Machine, while keeping active `Take` recordings intact.
- **Multi-Pass Acoustic Phase Isolation & Live Monitoring Advisories (`dev-f87`):** Partitioned automatic multi-mic phase alignment (`ALIGN Φ`) by recording batch so overdub passes and isolated virtual instrument or external MIDI hardware tracks are never cross-correlated against live acoustic microphone groups, and added high-latency instrument advisories to Low-Latency Monitoring.
- **Drum Machine One-Shot Percussion Gate, Playhead Visibility & Metallic Matrix Retuning (`dev-drh`):** Aligned default `100%` step gate behavior with live pad auditioning so percussion hits follow natural voice decay without premature choking, replaced per-cell playhead borders with an always-visible continuous thin-line playhead, and retuned the 6-oscillator Metallic Matrix hi-hat and cymbal engine for crisp upper-band sheen and DC-free fast rolls.

## [0.5.2] - 2026-11-20

### Fixed

- **Live Wireless `MIXER` Auto-Subscription, Hardware Gain Capture & Honest Pre-Sync State (`dev-3fe`):**
  - Fixed automatic `CVMX` `MixerSubscribe` lease activation (`5.0 s` renewal, `1.0 s` pre-sync retry, superseding subscribe eviction, desktop restart recovery, and clean tab-exit unsubscribe), unified monotonic gesture-override timing, wired `CAPTURE HW` (`0x0604`) end-to-end into desktop `session.json`, added `0..31` + Subgroup/Aux channel selection and per-routing scribble-strip colors, and removed pre-seeded placeholder strips and meters from production builds in favor of an explicit `"SYNCING CONSOLE OVER UDP :48048..."` pre-sync state.
- **Android Tablet Taskbar Full-Screen Dual Fix & Multi-View Post-Inset Layout Adaptation (`dev-3r1`):**
  - Added sticky immersive fullscreen (`BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE` with `[FULL]` toggle), `WindowInsets` (`navigationBars ∪ tappableElement ∪ captionBar`) safe bottom padding on `ConsoleBottomNavigationBar`, `adjustResize` window handling, and post-inset viewport scaling across all 6 Cave Companion views (`PAIR`, `REMOTE`, `MIXER`, `CAMERA`, `TAKES`, `PLAYER`) so bottom navigation tabs and transport controls stay clear of persistent tablet taskbars and system navigation bars.

## [0.5.1] - 2026-11-18

### Added

- **Android Docked `380 dp` Focus Strip Inspector & Dual-Posture Phone `MIXER` Layouts (`dev-2ca.4.3`, `dev-2ca.4.5`):**
  - Extracted dedicated `MixerFocusInspector.kt` and `MixerPhoneLayouts.kt` modules providing the tablet `380 dp` Docked Focus Strip (hardware `HW GAIN` `-12..+60 dB` with `-18..-12 dBFS` sweet-spot halo, `600 ms` hold-to-toggle `+48V` safety interlock, ramped session gain push confirmation sheet, digital `TRIM`/`Ø`/`Φ`, touch-interactive 4-band Parametric EQ + HPF curve with pinch `Q`, VCA/FET/Opto Compressor curve & GR history, 8 Aux sends, bus routing, and snapshot recall/save) plus phone portrait 4-channel bank / swipeable **Line-Check Focus Mode** (`< PREV | CH xx | NEXT >`) and landscape 8-channel pocket bridge.
- **Full iOS SwiftUI `MixerConsoleView` Parity (`dev-2ca.4.4`, `dev-2ca.4.5`):**
  - Added full iPad Pro 11" (`12-Ch` Precision / `18-Ch` Overview bay, `Sends-on-Faders`, `360 pt` Docked Focus Strip with touch-interactive EQ/HPF, Compressor, Preamp/`+48V` `600 ms` hold, and Snapshots) and iPhone 16 Pro / SE Portrait & Landscape layouts in `MixerConsoleViews.swift` wired to `60 fps` zero-allocation `caverec_mobile_engine_read_mixer_meters` polling.

### Changed

- **Desktop Async Camera Capture/Encode Worker, Filmstrip Thumbnail Loader, Cold-Boot Hydration & Out-of-Process Plugin Scanner (`dev-y2s.6`, `dev-y2s.10`):**
  - Moved live desktop camera H.264 encoding (`VTCompressionSession` / V4L2 / MediaFoundation), camera hardware stream open/close with latched busy-camera backoff, timeline filmstrip GOP thumbnail decoding (`VideoThumbnailBackgroundLoader`), cold-startup hydration, and out-of-process CLAP/AU plugin bundle scanning off the `60 Hz` UI thread, enforced by automated static UI-thread non-blocking lint checks.

### Fixed

- **Dynamic Window-Resize Timeline Viewport Bounds & Active-Surface `1:1 ZOOM` (`dev-5ye`):**
  - Subscribed `CaveRecApp` to `iced::window::resize_events()` (`CaveRecMessage::WindowResized`) to synchronize live canvas widths across `multitrack_timeline`, `channel_inspector.timeline_editor`, and `console.timeline_editor` while preserving `visible_samples`, and routed `1:1 ZOOM`, `ZoomIn`, `ZoomOut`, and `StepCursor` through the active workspace tab bounds so `smp/px` readouts match the live rendered canvas (`256.0 smp/px` at `1:1 ZOOM`).

## [0.5.0] - 2026-11-16

### Added

- **Wireless Companion `MIXER` Console & Personal `Sends-on-Faders` Cue Mixing (`dev-2ca.3.1..4.5`):**
  - **6th-Tab Wireless Studio `MIXER` (`PAIRING | REMOTE | MIXER | CAMERA | SESSIONS | PLAYER`):** Added a real-time wireless mixer console for Android tablets (`1920x1200` `1.5x`), iPad Pro 11", and compact phones with `12`/`18`-channel fader banks (`CH 1–12`, `CH 13–18`, `BUS / AUX`, `MAIN`), `60 Hz` vertical drag faders, `40`-segment `50 Hz` LED peak/RMS meters, and a docked `380 dp` **Focus Strip Drawer** (hardware preamp gain, `+48V` phantom, polarity `Ø`, 4-band Parametric EQ + HPF touch curve, VCA Compressor, and 8 Aux sends).
  - **`Sends-on-Faders` Personal Headphone Cue Mode (`MY MIX: AUX 1..8`):** One-tap amber **`SENDS ON FADERS`** mode flips every channel strip's main fader to control that channel's send level into the musician's personal Aux cue mix (`Aux 1–8`).
  - **Low-Jitter UDP `:48048` Mixer Protocol (`CVMX` / `CVMT` / `CVMS`):** Added zero-allocation `<= 1400`-byte UDP datagram codecs for `60 Hz` outbound parameter coalescing (`CVMX`), `50 Hz` 40-strip meter broadcast (`CVMT`), and `10 Hz` / on-change chunked mixer state synchronization (`CVMS`) with monotonic `command_seq` echo suppression.
- **Native `OSC Stagebox` Hardware Preamp & `+48V` Phantom Control (`crates/osc_stagebox`, `dev-2ca.1.1..2.4`):**
  - **X-Air OSC (`XR18`/`MR18`/`X18`/`XR16`/`XR12`, UDP `:10024`) & X32 OSC (`000..127`, UDP `:10023`) Stagebox Engine:** Added a zero-allocation stack OSC 1.0 codec, `/xremote` subscription renewal, multi-NIC + `169.254.x.x` link-local direct-Ethernet stagebox discovery, and bidirectional hardware head-amp gain (`-12.0..+60.0 dB` in `0.5 dB` steps) and `+48V` phantom power synchronization.
  - **Desktop Channel Strip Zone-2 Copper `PRE` Gain Slider & Protected `+48V` Hold Interlock:** Added the copper hardware **`PRE`** gain slider and **`+48V`** phantom badge to every desktop channel strip and the Top-Deck **`STAGEBOX`** status pill / configuration modal, protected by a **`600 ms` hold-to-toggle `+48V` safety interlock** and a **`3.0 dB / 25 ms` ramped session gain push** to prevent abrupt preamp jumps.

### Changed

- **Non-Blocking Desktop & Mobile UI Architecture & Zero-ANR I/O Offloading (`dev-y2s.1..10`):** Eliminated synchronous disk, network, and process I/O from `60 Hz` desktop and mobile UI threads via background job runners, lock-free `ArcSwap` / `SeqLock` snapshots, cached Session Reel metadata, non-blocking OS file dialogs, background Google Drive OAuth/sync workers, and asynchronous offline bounce, stem export, and `.mp4` split-screen video mixdown pipelines.
- **Workspace-Wide Deep-Module Architecture Restructuring (`dev-51h.1.1..6.6`):**
  - **Extracted `crates/offline_bounce` & `crates/nam_trainer` (`dev-51h.5.1..6`):** Extracted headless offline audio rendering and Neural Amp Modeler (`WaveNet` + multi-resolution STFT loss) training into dedicated crates, unified all 8 RIFF/BWF parsers in `disk_io`, and unified `session_store::export_ir` across all 6 DAW interchange exporters.
  - **Canonical `dsp_core::ParamSpec` Registry, Shared `TptSvfState` / `TruePeakDetector` Kernels & `PdcDagWorkspace` (`dev-51h.2.1..5`, `dev-51h.4.1..5`):** Unified parameter laws across all 15 built-in processors, upgraded `session_store` undo history to v3 (`SetSlotParam`), deduplicated 13 SVF and 4 true-peak DSP kernels, and extracted `StripWorkBus` and `PdcDagWorkspace` in `engine_graph`.
  - **Unified `MobileUiAction` / `MobileUiSnapshot` FFI Envelope & Modular Sub-Controllers (`dev-51h.3.1..4`, `dev-51h.6.1..6`):** Consolidated the mobile C-ABI / UniFFI surface into a single action/snapshot envelope with thin SwiftUI and Jetpack Compose shells, decomposed `video_calibration_modal.rs` and `CaveRecApp` into focused sub-controllers (`0` files `> 2,500` lines), and eliminated all `#[allow(clippy::too_many_arguments)]` suppressions across the workspace.

## [0.4.5] - 2026-11-10

### Changed

- **DAW-Coupled Mobile Camera Recording Workflow (`dev-6v7`):** Replaced the standalone local-only Camera View record button on Android and iOS with a studio-synchronized **Camera Armed** toggle (`CAMERA ARMED FOR DAW RECORD`) plus **`RECORD DAW TAKE`** / **`STOP TAKE & SYNC`** remote transport controls so companion cameras start, finalize, and upload in lockstep with the desktop workstation's `Take` lifecycle.
- **Direct Clock-Synchronized Mobile Rear Torch Latency Calibration (`dev-sjr`):** Simplified on-phone 4-pulse Rear LED Torch calibration to solve camera sensor/ISP latency directly against UDP-clock-disciplined torch timestamps without requiring an on-phone speaker-to-microphone audio loop, and automatically combined the companion's optical offset with the desktop workstation's studio microphone calibration in the **Camera Calibration & Sync** modal.

### Fixed

- **Mobile Camera Recording Finalization & Streaming `.mp4` / `.vididx` Ingest (`dev-6v7`):** Fixed mobile camera recording finalization across Android (`Camera2` / `MediaCodec`) and iOS (`AVAssetWriter`) by adding streaming file-path finalization (`finish_camera_recording_from_path`, eliminating 64 MiB JNI byte-array limits), enforcing deterministic end-of-stream (`EOS`) encoder drain ordering, hardening teardown against transient clock-lock dips, and preventing re-entrant double-stop races.
- **Wireless LAN `:48049` Camera Angle Sync & Zero-Take Session Manifests (`dev-6v7`):** Fixed wireless LAN take video-angle transfer and desktop timeline ingestion so `0`-take sessions sync cleanly, `Camera + Player` role devices can push recorded video angles, remote takes are marked verified only after desktop manifest merge confirmation, and companion sync triggers immediately on desktop `Record` start and stop.

## [0.4.4] - 2026-11-10

### Added

- **Camera Angle Removal (`- REM CAM` / `DEL`), Multi-Lane Camera Filmstrips & Auto-Pruned Companion Cameras (`dev-yuw`):** Added `- REM CAM` and per-row `DEL` camera angle removal actions in the desktop camera mapping table, automatic synchronization and pruning of revoked or unassigned mobile companion camera entries from the paired device registry, and dedicated per-camera `wgpu` filmstrip lanes on the Waveform Timeline.
- **Enlarged Mobile Camera Viewfinder & Take Player Video Viewports (`dev-fdx`):** Enlarged the `16:9` mobile camera viewfinder and multi-angle Take Player video viewports across phone (`~220–340 dp`) and 2-pane tablet/landscape layouts, added sensor aspect-ratio scaling on Android portrait viewfinders, and moved the **Optical Flash Sync Calibration** controls into a collapsible drawer on iOS and Android.

### Fixed

- **End-to-End Mobile Companion 4-Pulse Rear Torch & Audio Camera Latency Calibration (`dev-eew`):** Fixed mobile companion 4-pulse camera latency calibration across Android and iOS by scheduling `80 ms` rear LED torch pulses anchored to `mapCameraFrameToSamplePos(nowNs)`, emitting the `3.0 s` 4-pulse Vernier audio click stimulus, capturing live microphone audio and camera Y-plane luminance ramps, and computing sub-frame calibrated camera latency (`device_calib_micros`).
- **Android Companion `STOP & PUSH TO DAW` Camera Recording Finalization & LAN Sync Retry (`dev-yuw`):** Synchronized Android `Camera2` / `MediaCodec` recording finalization before triggering wireless LAN upload and added automatic LAN sync retry when pushing recorded `.mp4` / `.vididx` camera angles to the desktop workstation.
- **Revoked Mobile Companion Re-Enrollment with Rotated Pairing Credentials (`dev-u40`):** Fixed paired device registry credential watermarks so a previously revoked mobile companion (`device_id`) can cleanly re-enroll when scanning a newly rotated desktop pairing QR code or 6-digit PIN.

## [0.4.3] - 2026-11-09

### Added

- **`COPY PAIRING URL` Clipboard Action in Desktop `Pair Mobile Companion` Modal (`dev-5hh`):** Added a one-click **`COPY PAIRING URL`** button with visual **`COPIED TO CLIPBOARD`** feedback to the desktop **Pair Mobile Companion** modal so the `caverec://pair?...` URI can be copied directly to the system clipboard alongside QR scanning and 6-digit PIN entry.

### Fixed

- **Android Google Pixel 9 Studio Clock Lock & Camera Node Wireless Sync (`dev-enj`):** Aligned operating-system monotonic clock domains between mobile companions and the desktop studio clock server (`CLOCK_MONOTONIC` / `SystemClock.elapsedRealtimeNanos()` / `mach_continuous_time()`), added continuous background UDP `:48048` clock-sync polling on Android so the top-bar **Studio Clock Lock** badge locks reliably on Google Pixel 9 (`arm64-v8a`), and hardened mobile camera node timestamp alignment and post-take `.mp4` / `.vididx` wireless transfer.

## [0.4.2] - 2026-11-08

### Added

- **Time-Aligned `wgpu` Video Filmstrip Lane, 35 mm Sprocket Tick Rails & Interactive `16:9` Frame Loupe Popover (`dev-mwc.1..2`):**
  - **Time-Anchored Video Clip Span & Sub-GOP Frame Thumbnails (`dev-mwc.1`):** Replaced full-width keyframe-only thumbnail stretching with time-anchored video clip spans (`clip_start_sample + clip_trim_samples`), sub-GOP frame thumbnail decoding (`decode_thumbnail_strip`), a custom `wgpu` filmstrip texture shader (`video_filmstrip.wgsl`), and top/bottom 35 mm sprocket tick rails marking exact frame boundaries.
  - **Interactive Pointer Skimming & Floating `16:9` `NV12` Frame Loupe Popover (`dev-mwc.2`):** Moving the pointer across any camera filmstrip lane renders a cyan skimmer hairline, a floating `16:9` `BT.709` high-resolution frame loupe popover (`#F<frame> · <MM:SS.mmm>`), and a vertical transient alignment guide across the audio tracks below for visual drumstick/pick attack alignment.
- **Cave Companion Mobile UX & Studio Hardware Graphics Redesign (`dev-9cr.1..6`, `dev-o6f`):**
  - **Anodized Studio Design System, Bundled `Iosevka Term SS14` Fonts, App Icons & `CaveLogoBadge` (`dev-9cr.1`, `dev-o6f`):** Added custom iOS (`AppIcon.appiconset`) and Android adaptive launcher icons (`mipmap-*`), a top-bar `CaveLogoBadge`, bundled `Iosevka Term SS14` (`Regular`, `Medium`, `Bold`) typography, vector hardware icons, and a unified top **Studio Status Bar** across all companion screens.
  - **Musician-Friendly Onboarding, Segmented QR/PIN Switcher & Paired Connection Sheet (`dev-9cr.2`):** Streamlined the **Pair** tab with a segmented **`SCAN STUDIO QR`** / **`6-DIGIT PIN`** switcher, a quick-launch **`OPEN REMOTE DEMO`** link, and a tap-to-inspect paired studio connection sheet with two-step **`Unpair Device`** confirmation.
  - **Zero-Scroll Remote Control Console, 16-Channel Segmented LED Meter Bridge & Safe `Discard Take` Confirmation Modal (`dev-9cr.3`):** Redesigned the **Remote** tab so the full transport deck, 16-channel `40`-segment LED meter bridge (`-60..0 dBFS` with peak-hold ticks and clip latches), and scrub timeline fit without vertical scrolling on compact phones, protected by a two-step **`Discard Recording?`** confirmation modal (`CANCEL` / `DISCARD TAKE`).
  - **`16:9` Cinema HUD Camera Viewfinder, Friendly Angle Labels & FPS Selector (`dev-9cr.4`):** Redesigned the **Camera** tab around an unoccluded `16:9` letterboxed viewfinder with translucent top/bottom HUD rails, friendly camera angle pills (`ULTRA-WIDE`, `WIDE`, `TELEPHOTO`, `FRONT` instead of raw sensor IDs), `24`/`25`/`30`/`50`/`60 FPS` pills, and an expandable 16-channel mini-meter drawer.
  - **High-Density Session Browser, Video-First Multi-Angle Take Player & Tablet Landscape 2-Pane Split Console (`dev-9cr.5..6`):** Added collapsible Session/Take cards with inline `▶ PLAY` and sync pills, a video-first multi-angle Take Player with pinned transport controls, and an adaptive 2-pane landscape split console for iPad and Android tablets (`>= 700 dp/pt`).

### Changed

- **Desktop DAW UI, Public Website & User Manual Studio Terminology Cleanup (`dev-6na.1..7`):** Replaced internal engineering and DSP implementation jargon across all desktop views, the public website (`site/index.html`), and all 9 chapters of the User Manual (`docs/manual/`) with clear musician-facing studio console language:
  - Renamed `EPHEMERAL WORKING BUFFER` to **`LIVE MIX`** (`UNSAVED LIVE MIX` / `RETURN TO LIVE MIX`), replaced `monotonic rev` with a compact `#N` revision counter, stripped `'HERO '` and `'(XY)'` spec meta-labels and discretization math acronyms (`TPT SVF`, `4x OVS`, `FIR`/`IIR`) from processor views, and updated `50 FPS` video, mobile pairing, and cloud sync copy (`dev-6na.1..6`).
  - Regenerated all 20 Retina (`2.0x`) User Manual screenshots with real multi-track BWF drum/bass/guitar/vocal studio waveforms (`dev-6na.7`).

### Fixed

- **Mobile Companion Pairing (`10 px/module` QR), Android `libdl.so` JNI Linker, `Camera2` `60fps` Viewfinder & Desktop Mobile Camera Routing (`dev-hei`):** Enlarged the desktop pairing QR code (`10 px/module` with a `4-module` quiet zone), removed the false-positive desktop self-pair guard so same-subnet devices pair reliably, linked `libdl.so` for Android Bionic symbols alongside a persistent debug keystore, fixed Android `Camera2` `PreviewView` surface mounting and `60 fps` negotiation, routed paired mobile camera angles into the desktop `CAM SYNC` selector, and made `FULL-WINDOW FLASH` calibration paint a full-viewport `#FFFFFF` flash.

## [0.4.1] - 2026-11-08

### Added

- **Full-Window White Flash & Interactive Visual Clapperboard Camera Calibration Modes (`dev-766`):** Added two new calibration modes to the **3-Second Camera Latency Calibration Modal** alongside the 4-pulse Vernier flash:
  - **Full-Window White Flash (`FULL-WINDOW FLASH`):** Expands the calibration modal into a full-window `#FFFFFF` maximum-luminance white flash during each `80 ms` pulse so built-in laptop webcams (`FaceTime HD Camera`) facing away from the display reliably detect reflected room and face illumination changes.
  - **Interactive Visual Clapperboard (`CLAPPER / HAND CLAP`):** Captures a 3-second audio-video window while you clap your hands in front of the lens, automatically detects the direct-path acoustic transient peak (`s_audio`), and presents an interactive `-5..+5` frame-stepping filmstrip inspector (`[◀ PREV FRAME]` / `[NEXT FRAME ▶]`) so you can step to the exact video frame of hand contact (`s_video`) and commit `device_calib_micros`.
- **Direct `VIDEO MIXDOWN / FCP` Entry Point in `SESSION REEL` (`dev-6nb`):** Added a dedicated **`VIDEO MIXDOWN / FCP`** action button in the `SESSION REEL` (`CMD/CTRL+4`) Take detail action bar alongside the Top Deck `CAM SYNC` and `WAVEFORM TIMELINE` entry points, plus sequential `VideoMix<NNN>.mp4` (`VideoMix001`, `VideoMix002`, ...) auto-incrementing mixdown numbering.

### Fixed

- **Camera Video Recording Playback Speed & `30 fps` / `60 fps` Frame-Rate Negotiation (`dev-dko`):** Fixed a bug where `CaveRecApp::step_engine_tick` passed the fixed `512`-sample `ENGINE_TICK_BLOCK_FRAMES` constant instead of actual elapsed `hw_delta_frames` (`~800` samples/tick at `48 kHz` / `60 Hz`) to `record_camera_frames_for_audio_block`, which previously caused recorded local camera video to play back `1.5625x`–`1.667x` too fast, and updated `negotiated_frame_rate_for_uuid` and `VideoMixdownModalState` to honor native `30 fps` / `60 fps` cameras when `50 fps` / `25 fps` modes are unavailable on the hardware sensor.
- **MP4 Video Mixdown Re-Export `_Mixes/` Symlink Aliasing & Duplicate `START`/`COMMIT` Trigger (`dev-6nb`):** Fixed `VideoMixdownConfig::validate()` (`resolve_comparable_path`) so re-exporting a video mixdown compares the canonicalized parent directory plus leaf filename of `project_mixes_symlink_path` without following an existing relative symlink in `<ProjectTag>/_Mixes/`, and made `COMMIT EXPORT` reuse an already-completed `START EXPORT` render without triggering a redundant second encode.
- **Non-Blocking Host LAN Sync Background Worker (`dev-1ni`):** Offloaded desktop TCP `:48049` LAN sync file reception, post-`Take` `.flac`/`.mp3` `Print` staging, and mobile camera `.mp4`/`.vididx` ingestion onto a background worker thread so multi-megabyte companion transfers never stall the `60 Hz` desktop UI thread.
- **Android Google Pixel 9 Companion QR Pairing, Camera Lifecycle & Background LAN Sync (`dev-kdl`):** Fixed `Camera2` QR scanner `PreviewView` surface lifecycle and URI parsing on Google Pixel 9 (`arm64-v8a`), offloaded UDP/TCP companion sync calls off the Android main UI thread, and hardened LAN `Take` list refresh and `Media3 ExoPlayer` playback switching.
- **iOS Companion Async Network Offloading, QR Autofocus, FFI `RwLock` & Take Player Loading (`dev-fnj`):** Offloaded iOS UDP/TCP sync polls to background queues, enabled continuous autofocus and manual QR/PIN fallback in the iOS pairing camera sheet, replaced contended FFI mutex locks with non-blocking `RwLock` read paths, and wired local `.mp4`/`.flac`/`.mp3` file URL resolution into `AVPlayerLayer` Take Player playback.

## [0.4.0] - 2026-11-07

### Added

- **Desktop Time-Synced Multi-Camera Studio Video Suite (`dev-05i.1..10`, `dev-ju4.1..4`):** Sample-accurate multi-camera video recording and monitoring locked directly to the `48 kHz` studio audio clock inside every independent `00:00:00.000` (`t = 0`) `Take`:
  - **Hardware-Accelerated `50 fps` / `25 fps` CFR Video Capture:** Native multi-camera capture across macOS (`AVFoundation` + `VideoToolbox` H.264/HEVC) and Linux (`V4L2`) locked to the `48 kHz` audio crystal (`960` samples/frame at `50 fps`, `1920` samples/frame at `25 fps`, `50 Hz` mains anti-flicker shutter lock, zero B-frames, `0.5 s` GOP) writing `<TakeFolder>/video/*.mp4` alongside a `.vididx` binary frame-to-sample sidecar index.
  - **Sample-Accurate Clock Bridge & 3-Second Camera Latency Calibration Modal:** Exact integer nanosecond sample-clock bridge (`125,000 / 6 ns` per `48 kHz` sample) paired with a guided **3-Second Camera Latency Calibration Modal** using a 4-pulse Vernier screen/LED flash and studio monitor click solver to measure and compensate optical-to-acoustic camera pipeline latency.
  - **Real-Time Planar `NV12` Video Monitor & `VideoTimelineStrip` Filmstrip:** Custom `BT.709` planar `NV12` video monitor canvas and `Waveform Timeline` camera filmstrip lane with per-angle `clip_trim_samples` fine alignment slider.
- **Multi-Camera Split-Screen `.mp4` Mixdown, Post-Take Dual Audio `Print`s & Final Cut Pro `.fcpxml` v1.9 Multicam Exporter (`dev-05i.11..15`, `dev-ju4.3`):**
  - **Planar `NV12` Split-Screen Compositor & Hardware `.mp4` Muxer:** Five studio multi-camera layouts (`Single`, `SideBySideCrop` with per-camera `pan_x` framing, `SideBySide16x9`, `ThreeCamBand`, and `QuadGrid2x2`), offline `.mp4` hardware muxer (`960/1920 -> 1024` sample `AAC-LC` FIFO audio bridge), and automatic post-`Take` dual `24-bit` `.flac` + `48 kHz` gapless `.mp3` `Print` generation.
  - **Native Final Cut Pro `.fcpxml` v1.9 Video Lanes & `<mc-clip>` Multicam Export:** Extended `EXPORT TAKE` with native `.fcpxml` v1.9 synchronized `<mc-clip>` multicam angles, `<adjust-crop>` split-screen geometry, and `<timeMap>` sample-locked timelines alongside `32-bit` float BWF stems and stereo `Print`s.
- **Cave Companion Mobile Ecosystem for Android (`.apk`) & iOS (`.ipa`) (`dev-05i.16..32`, `dev-xfr.1..6`, `dev-6t2.1..4`, `dev-ju4.5..7`):**
  - **Desktop `Pair Mobile Companion` Modal & Low-Latency Studio LAN Protocol:** One-scan `caverec://pair` `BLAKE3` QR code pairing (with 6-digit PIN fallback, granular `DeviceRole` permissions, and Companion download QR), UDP port `48048` (`AC_VO` Wi-Fi QoS) real-time clock sync (`CVTM`), MAC-authenticated remote transport (`CVCM`), `60 Hz` playhead scrubbing (`CVSC`), `25 Hz` 16-channel meter broadcast (`CVST`), and TCP port `48049` binary LAN sync with `.part` resume and `BLAKE3` verification.
  - **Wireless `1080p50` CFR Mobile Camera Node (`caverec-v0.4.0-android-arm64.apk`, `caverec-v0.4.0-android-universal.apk` & `caverec-v0.4.0-ios-arm64.ipa`):** Turns Android and iOS phones into sample-locked wireless studio cameras featuring a live hardware camera viewfinder (`Camera2`/`PreviewView` on Android, `AVCaptureVideoPreviewLayer` on iOS), Clock Lock Badge, 16-channel mini console meters, red recording tally border, rear LED Torch 4-pulse latency calibration, hardware H.264 `.mp4` muxing (`MediaCodec`/`MediaMuxer` on Android, `AVAssetWriter` on iOS), and automatic TCP `48049` `.vididx` + `.mp4` push with desktop `Take` timeline auto-ingest on `StopRecord`.
  - **Multi-Angle & Multi-Print Mobile Take Player:** Hardware-decoded mobile review player (`Media3 ExoPlayer` `PlayerView` on Android, `AVPlayerLayer` on iOS) with a `60 Hz` 3-zone PLL synchronizer for instant switching across camera angles, split-screen renders, and `.flac` / `.mp3` `Print`s and `Mixdown`s.
- **Unified Google Drive v3 Resumable Video/Print Sync & Mobile Storage Tiering (`dev-05i.33..38`):** Single-call `appProperties.caverec_blake3` cross-device deduplication (avoiding redundant cloud uploads when `.mp4` camera angles or `.flac`/`.mp3` `Print`s have already synced over LAN), `8 MiB` chunked Resumable Uploads (`HTTP 308`), verified streaming downloads, Mobile OAuth 2.0 PKCE, and configurable mobile storage cache tiering.
- **macOS Developer ID Code Signing, Hardened Runtime, Mac App Store (`.pkg`) & iOS App Store Pipeline (`dev-52j`, `dev-xfr.2..5`):** Added `scripts/sign-notarize-macos.sh`, `scripts/package-macos-appstore.sh`, `scripts/publish-ios-appstore.sh`, and `docs/APPLE_SIGNING_AND_APP_STORE_GUIDE.md` supporting inside-out Developer ID Application signing, Hardened Runtime audio/camera/plugin entitlements, automated Apple `notarytool` notarization, and App Store Connect API TestFlight / Mac App Store packaging.

### Fixed

- **End-to-End Hardware Camera, H.264 `.mp4` Decode/Mixdown, Live LAN Daemons & Mobile Viewfinder Remediation (`dev-ju4.1..7`, `dev-xfr.1..6`, `dev-6t2.1..4`):** Isolated production macOS `AVFoundation`/`VideoToolbox` and Linux `V4L2` capture/decode backends from test-only synthetic doubles (`dev-ju4.1..2`), wired real `VTDecompressionSession` H.264 scrub decoding, RGBA filmstrip bitmaps, and H.264+AAC `.mp4` mixdowns (`dev-ju4.3`), wired live 3-second RT audio-visual camera calibration and background UDP `:48048` / TCP `:48049` companion daemons in `daw_ui` (`dev-ju4.4`), wired native Rust C-ABI/JNI FFI bridges across iOS (`libcaverec_mobile_core.a`) and Android (`libcaverec_mobile_core.so`) (`dev-xfr.1`, `dev-xfr.6`), wired live iOS `AVCaptureVideoPreviewLayer` viewfinders, `AVAssetWriter` H.264 `.mp4` recording, hardware torch & `AVPlayerLayer` Take Player (`dev-ju4.5`), wired Android runtime camera permissions, `Camera2`/`PreviewView` viewfinders, `MediaCodec`/`MediaMuxer` H.264 `.mp4` recording, hardware torch & `Media3 ExoPlayer` `PlayerView` Take Player (`dev-ju4.6`), and enforced the 15-container media verification audit (`audit_media_containers.py`) and anti-alibi static gate (`anti_alibi_gate.py`) (`dev-ju4.7`).

## [0.3.1] - 2026-11-02

### Added

- **World-Class Mastering `.nam` (`A2` WaveNet) Hardware Capture Trainer Mode (`dev-nfy`):** Added the `Mastering` (`PRESET: MST A2` / `MASTERING A2`) quality preset to the 3-step Guided Hardware Amp & Pedal Capture Wizard (`CAP`) alongside `Standard` (`PRESET: STD A2`, `150` epochs on the full 3-minute conditioning sweep) and `Turbo` (`PRESET: TRB A2`, `60` epochs on a compact sweep). Mastering mode trains canonical 23-layer `A2` WaveNet models for up to `1,000` epochs on the full 3-minute excitation sweep with held-out validation checkpointing (automatically retaining the lowest validation ESR model weights), adaptive `ReduceLROnPlateau` learning-rate halving (`0.5x` after `8` plateau epochs down to `1.0e-5`), automatic train-until-convergence early stopping (`20` plateau epochs), and an interactive **`[STOP & KEEP BEST]`** button in the live training progress modal.
- **`2x` / `4x` Polyphase Half-Band IIR Oversampling & `ParamBank<N>` Parameter Smoothing (`dev-zkn`):** Added zero-allocation `HalfBandCascade` `2x`/`4x` polyphase half-band allpass IIR oversampling in `dsp_core` (wired into `AmpRigProcessor` and `NamProcessor` to suppress high-frequency harmonic foldback distortion across non-linear vacuum-tube stages and `.nam` neural amplifier inference), paired with the unified `ParamBank<N>` per-sample linear parameter smoother and encapsulated dual-path `GateProcessor` detector state.

### Changed

- **Cached 60 Hz Static Backdrops Across Large Channel Inspector Views (`dev-ca0`):** Cached static coordinate grids, dB/frequency scales, and diagnostic backdrops via `canvas::Cache` across `AuxReverbLargeView`, `AuxDelayLargeView`, `ModulationLargeView`, `DeEsserLargeView`, `VocalRiderLargeView`, and `InteractiveXYPadCanvas` (`XyPad`), eliminating redundant 60 Hz geometry tessellation while keeping live playheads, transfer curves, and telemetry traces responsive.
- **Unified `ValueSliderSpec`, `KeycapButtonSpec` & Transactional Recent-Sessions Persistence (`dev-79d`):** Consolidated slider and hardware keycap widget specifications across 51 UI modules, sanitized non-finite widget bounds, and made `WelcomeActionContext` recent-sessions registry updates transactional with rollback on I/O failure.

### Fixed

- **Exhaustive Declarative `ContinuousParam` Sanitization & Surface Routing (`dev-42a`):** Replaced partial parameter clamping with an exhaustive declarative range table covering all 117 `ContinuousParam` variants (guarding against `NaN`, `±Infinity`, and out-of-range persisted or surface values) and wired `ConsoleSurfaceRoute::Param` action dispatch across all console surfaces.

## [0.3.0] - 2026-11-01

### Added

- **Standalone & Integrated Speaker Cabinet & Impulse Response Processor (`CabIr` — `dev-znx.1..3`):** 8 modeled guitar and bass speaker cabinets (`bypass`, `british_4x12_greenback`, `vintage_4x12_v30`, `american_1x12_open`, `boutique_2x12_alnico`, `bass_8x10_sealed`, `bass_1x15_ported`, `doom_4x15_sludge`) paired with zero-latency partitioned FFT `.wav` and linear `.nam` Impulse Response (`IR`) convolution, a 3-tier self-contained `CabIrLibrary` (`Factory` built-in IRs, `<LibraryRoot>/.caverec/cab_irs/` User Library, and portable `<SessionFolder>/irs/` + `<TakeFolder>/irs/` storage), an integrated `AmpRig` Cabinet/IR selector active in both `[CIR]` tube and `[NAM]` neural capture modes with `HEAD ON` / `HEAD BYP` amp-head bypass, and a standalone reorderable `CabIr` processor slot for placing modulation, delay, or external stompboxes between the amp head and speaker cabinet.
- **Multi-Instance Slot-Indexed 8-Slot Channel Strip Rack (`dev-8r5.1..3`):** Full multi-instance processor support across all 8 rack slots (`rack_slots: [PersistedRackSlot; 8]`) on every Input Track and `Subgroup` Bus, allowing multiple instances of any built-in processor (`EQ`, `Compressor`, `Gate`, `TapeSaturation`, `AmpRig`, `CabIr`, `Modulation`, `LadderFilter`, etc.) on the same strip with independent per-slot atomic gain-reduction/telemetry readouts, active-slot `Channel Inspector` focus routing (`active_inspector_slot`), and lossless `v1 -> v2` schema migration across every `Project`, `Session`, `Take`, `Pass`, `Snapshot`, `Present Stash`, and studio template.
- **Channel Inspector Large Native Processor & Plugin UI Suite (`dev-hwz.1..16`):** Dedicated full-height interactive graphical views in the `Channel Inspector` (`CMD/CTRL+3`) across all 15 built-in console, rack, `Aux Return`, and `Master Bus` processors plus hosted `CLAP` / macOS `Audio Unit` (`AUv2`/`AUv3`) and `! MISSING` `Ghost Slot` inserts:
  - **Shared `InteractiveXYPadCanvas` & Real-Time Diagnostic Canvases (`dev-hwz.0-pre`):** Geared-down 2D XY controller (`Shift` fine-adjust, `Double-Click`/`Alt+Click` unity reset, and `Tab` axis cycling) paired with 60 fps transfer-curve, envelope, and spectrum visualizers.
  - **Tone, Saturation, Dynamics & Pitch Views (`dev-hwz.1..8`):** Interactive views for `LadderFilter` (frequency response + `Cutoff × Resonance` XY pad), `TapeSaturation` (odd/even harmonic curve + `Drive × Bias` XY pad), `TransientShaper` (split Attack/Sustain differential envelope + `Attack × Sustain` XY pad), `MicroPitchDoubler` (stereo L/R pitch-detune and delay field + `Detune × Delay` XY pad), `Modulation` (mode-specific LFO/phase scope + `Rate × Depth` XY pad), 3-variant `Gate` (`Expander`, `DrumBleed` `[LRN]` filter band, and `AmpDynamic` `H × SFM` state monitor), `DeEsser` (`120 Hz` plosive shelf + `2–16 kHz` split-band sibilance suppressor), and `VocalRider` (`±6 dB` rolling gain trace with `Breath & Bleed Freeze` indicator).
  - **Live-Take `Repair`, `GainUtility`, `AmpRig & CabIr`, `Aux Return` & `Master Bus` Views (`dev-hwz.9..14`):** Full-height `Repair` dashboard (12-harmonic `50/60 Hz` `HumCanceller` notch comb + ADC de-clipper history), `GainUtility` phase/correlation & `-18 dBFS` RMS trim calibrator, unified `AmpRig & CabIr` dual head/cabinet studio deck (`Drive × Presence` and `Mic Position × Air` XY pads), `Aux Return Reverb` decay spectrogram + `Pre-Delay × Decay` XY pad, `Aux Return Stereo Delay` (`Capstan Tape`, `BBD Analog`, `Pristine Digital`) echo tap visualizer + `Time × Feedback` XY pad, and `Master Bus` Brickwall Limiter (`Ceiling × Drive` transfer curve + `LUFS` / `4x` `dBTP` / `PSR` histogram).
  - **Hosted `CLAP` / `Audio Unit` & `Ghost Slot` Inspector Card (`dev-hwz.15`) & Collapsible Mini-Timeline (`dev-hwz.16`):** Floating `[OPEN GUI]` launcher, scrollable parameter bank, external sidechain tap selector, and one-click `LOCATE...` `Ghost Slot` relinking, plus a `[TIMELINE ▾]` toggleable Mini-Timeline giving full vertical room to the active processor canvas.
- **Live Loopback End-to-End Smoke Verification (`--live-smoke-test` — `dev-eey`):** Built-in automated end-to-end smoke test mode (`./scripts/live-smoke-test.sh`) exercising startup session creation, live multi-channel recording, BWF `.wav` stem finalization, and real-time mixer playback telemetry with zero buffer underruns.

### Changed

- **Unified `Iosevka Term SS14` (`500 UPM`) Console Typography (`dev-aov`):** Embedded official unmodified `Iosevka Term SS14` (`Regular`, `Medium`, `Bold`) with authentic `500 UPM` box-drawing geometry and center-dotted zero (`0`) across all console meters, readouts, scribble strips, and modal tables.
- **Deep-Module Workspace Architecture & Production/Test Separation (`dev-pvp.1..9`):** Extracted focused deep submodules across `daw_ui`, `session_store`, `engine_graph`, and `dsp_core`, and separated all unit tests (`unit_tests/`), shared test builders (`test_support/`), and integration suites (`tests/`) from production source files (`src/`).

### Fixed

- **Decoupled Library & Preferences Schema Versioning (`dev-89x`):** Isolated `ProjectRegistryFile` (`projects.json`), `StartupPreferences` (`preferences.json`), `KeymapFileManifest` (`keymap.json`), and `ClapPluginCatalog` (`clap_plugin_index.json`) onto independent `v1` schema constants so a `session.json` schema bump never triggers a false fallback that resets the user's `library_root` or preferences on startup.
- **macOS CoreAudio Input Stream Recovery & TCC Microphone Diagnostics (`dev-2yf`):** Added automatic channel-count retry and explicit macOS TCC Microphone permission status detection (`tccutil reset Microphone com.caverec.daw`) when CoreAudio returns zeroed input buffers or refuses hardware stream initialization.

## [0.2.0] - 2026-10-29

### Added

- **Human Musicianship Manifesto & Curated Native Console Suite (`dev-w96`):** Complete studio mixing, dynamics, tone-shaping, and restoration suite engineered for live bands playing together in one room without beat-grid or pitch-correction bloat:
  - **Guitar & Bass `AmpRig` & Native `.nam` (`A2` / `A1`) Neural Amp Capture (`dev-w96.7` & `dev-w96.8`):** 8-model vacuum-tube amplifier processor (`[CIR]` mode with `InputCalibrator` and decoupled `CabinetMicProcessor`) paired with a zero-allocation real-time SIMD WaveNet `.nam` (`A2` / `A1` / Slimmable) neural amp inference engine (`[NAM]` mode), two-tier self-contained `<LibraryRoot>/.caverec/amp_captures/` + `<SessionFolder>/models/` / `<TakeFolder>/models/` storage, `ConsoleListView` Capture Browser, and a 3-step Guided Hardware Capture & Training modal (`CAP`) with real `audio_io` loopback/sweep SPSC capture, GCC-PHAT + clock-drift lock alignment, and background Accelerate AMX / SIMD SGEMM backpropagation training with live ESR convergence graphing and A/B auditioning.
  - **Zero-Slot `PhaseAlignNetwork` & Two-Mode Multicore Polarity & Phase Maximizer (`dev-w96.3`):** Top-of-strip 5-stage cascaded allpass phase rotator (`10 ms` clickless dual-branch crossfade) driven by **Mode 1 (Instant Binary Polarity Maximizer, `< 50 ms`)** across connected acoustic cliques (`Low-End Weight 30–200 Hz`, `Broadband Loudness ITU-R BS.1770-4 LUFS`, `Transient Crest & Impact 60 Hz–6 kHz`, and `Anti-Comb Spectral Smoothness`) and **Mode 2 (Deep Multicore Spectral Phase & Allpass Solver, `30 s .. 30 min`)** using a 256-bin Hermitian Cross-Spectral Density (`CSD`) tensor, Complex Torus SDP relaxation with live `Coherence Efficiency %` ceiling, Viterbi DP, Lang-Laakso WLS Riemannian polish, and Parallel Tempering with five Topological Tunneling Moves (`T1`, `T2a`, `T2b`, `T3`, `T4`) populating loudness-matched **Candidates A, B, C, D** with `[GAIN-MATCH AUDITION]` and `PolarityAuditionStash` protection.
  - **Context-Aware 3-Variant Noise Gate (`Expander`, `DrumBleed`, `AmpDynamic`, `dev-w96.2`):** Smooth downward `Expander`, differential `DrumBleed` tom/snare isolation gate with one-click `[LRN]` drum fundamental lock (`55–350 Hz`, `Q = 4.0`), `1.5 ms` lookahead, and envelope-driven Dynamic Decay Low-Pass Filter (`20 kHz -> 250–800 Hz`), plus the stoner/doom/psych `AmpDynamic` gate combining `8x`-decimated autocorrelation pitch periodicity (`H`) and Wiener spectral flatness (`SFM`) for `-34 dBFS` `Whisper Clean Lock`, `1.5–5.0 s` `Feedback Bloom Lock`, `15–40 ms` `C²` quintic S-curve `Palm-Mute Clamp`, and split-band `HF Tame` de-hissing.
  - **Multi-Topology `VCA` / `FET` / `Opto` Compressor (`dev-22n`):** Selectable feed-forward RMS (`VCA`), ultra-fast `0.02 ms` discrete transistor (`FET`), and program-dependent dual-release photocell (`Opto`) compressor topologies across all Input Tracks, `Subgroup` Buses, and the `Master Bus`, plus continuous Sidechain Spectral Tilt.
  - **12-Band Dynamic EQ, `VocalRider`, Split-Band `DeEsser` & `MicroPitchDoubler` (`dev-ed3` & `dev-w96.6`):** Per-band threshold-driven Dynamic EQ mode across all 12 parametric bands (`B1..B12`), zero-latency `VocalRider` (`±6 dB`) with speech-weighted detector and `Breath & Bleed Freeze Gate`, two-stage `DeEsser` with `120 Hz` Dynamic Low-Shelf Plosive Arrestor and `2.0–16.0 kHz` split-band sibilance suppressor (`SC LISTEN`), differential envelope `TransientShaper`, and mono-compatible quadrature `MicroPitchDoubler`.
  - **3-Mode Stereo Delay, 4-Pole `LadderFilter`, `StudioPlateReverb` & 4-Mode `Modulation` (`dev-w96.5`):** Selectable `Capstan Tape`, 4096-stage `BBD Analog`, and `Pristine Digital` stereo delay modes with `Dynamic Ducking`, `12/24 dB/oct` (`2P`/`4P`) zero-delay feedback transistor `LadderFilter` with `Bass Comp` and bi-directional `Fast`/`Smooth` envelope follower, algorithmic 8-line Hadamard FDN `StudioPlateReverb`, and 4-mode `Modulation` (`ThroughZeroFlanger`, `DimensionChorus`, `OpticalPhaser`, and crossover `HarmonicTremolo`).
  - **Non-Destructive Live-Take Salvage & Timeline Mistake Surgery (`dev-w96.4`):** Two-tier `[REPAIR CLIPPING]` ADC de-clipper (`C²` quintic Hermite splines for `1–8` samples and 16th-order Burg AR linear prediction for `9–256` samples), 12-harmonic (`Q = 20–100`) `50/60 Hz` `HumCanceller`, range-bounded `Pass` comping (`[USE OD 02 IN RANGE]`), pre-insert `Clip Gain`, `[PATCH FROM SOURCE...]` bar/chord grafting with `±50 ms` cross-correlation phase lock, and `[SMOOTH OVER ARTIFACT]` (`5–150 ms`) spectral spot-healing.
  - **Control Room Monitor Bar, `GainUtility`, `CALIBRATE ALL TRIMS` & Broadcast/Phase Metering (`dev-w96.1`):** Post-`Print` Control Room Monitor Bar with 4-band Linkwitz-Riley solo (`SUB`, `LOW`, `MID`, `HIGH`), `MONO (M⊕)`, `DIFF (L-R)`, `DIM (-20 dB)`, and `AUTO-LVL` loudness-matched bypass, `GainUtility` with one-click `-18 dBFS` RMS `CALIBRATE ALL TRIMS` and Elliptical Bass-Mono (`20–300 Hz`), plus `MeterProbe` ITU-R BS.1770-4 `LUFS` (`M`, `S`, `I`, `LRA`), `4x` oversampled True-Peak (`dBTP`), `PSR`/`PLR` crest-factor ballistics, Lissajous + 32-band Jellyfish Spectral Phase Scope, and 31-band 1/3-octave RTA (`-4.5 dB/oct` Studio tilt).
- **CLAP & macOS Audio Unit (`AUv2` / `AUv3`) Plugin Hosting, `PLUGINS` View & `Ghost Slot` Recovery (`dev-eji` & `dev-890`):** Persistent `clap_plugin_index.json` catalog, dedicated `PLUGINS` workspace view (`CMD/CTRL+7`, `PLUGIN MANAGER & INDEXED CATALOG (CLAP & AU)`) with incremental directory scanning, `CLAP` and `AUDIO UNIT` quick-filter pills, `[AU]` / `[CLAP]` format badges, and custom search folders, automatic macOS `'aufx'`/`'aumf'` Audio Unit synchronization on desktop startup with out-of-process XPC sandbox instantiation, three-tier floating `PLUGIN GUI` windows across macOS/Windows/Linux, dynamic `PDC`, and non-destructive `! MISSING` `Ghost Slot` state preservation with one-click `LOCATE...` relinking.
- **External Sidechain Routing (`dev-a8e`):** Per-slot external sidechain key source routing (`Track`, `Subgroup`, or `Aux Return` with `PreInsert`, `PostEq`, `PreFader`, or `PostFader` tap points, sidechain trim, and `SC LPF`) across built-in dynamics/filters and third-party CLAP/Audio Unit plugins with topological DAG scheduling and slot-level `PDC`.
- **Dynamic Console Topology (`0..32` Tracks, `0..16` Subgroups, `0..8` Aux Returns) & Stereo-Linked Input Channels (`dev-ow0` & `dev-46s`):** Add, remove, and inline-rename up to 32 mono or stereo-linked (`IN 1-2`) input tracks, 16 stereo `Subgroup` Buses, and 8 stereo `Aux Return` buses with banked Zone 4 strip sends and the Inspector Aux matrix.
- **Native Multi-DAW `Export Take` Interchange Suite (`dev-lms`):** One-click `EXPORT TAKE` workflow exporting any `Take` (`t = 0`) into `<TakeFolder>/export/` (and `<ProjectTag>/_Exports/`) as a native project for **REAPER (`.rpp`)**, **Ableton Live 11 (`.als`)**, **Ardour 7/8 & Harrison Mixbus (`.ardour`)**, **DAWproject (`.dawproject`)**, **Final Cut Pro / Logic Pro (`.fcpxml` v1.9)**, or a **BWF/iXML/MIDI/IR Bundle**.

### Changed

- **Unified Table-Driven 8-Slot Rack Architecture (`dev-w96.9`):** Refactored `RackSlotKind` and `BuiltinSlotKind` dispatch, conflict sanitization, and action translation across `engine_graph`, `session_store`, and `daw_ui` into a unified table-driven registry and decomposed large workspace modules into focused submodules.

### Fixed

- **Multi-Channel Audio Interface Selection & Input Routing (`dev-4es`):** Automatically prefer multi-channel studio audio interfaces over 2-channel built-in system microphones on startup while preserving a unified hardware output clock.

## [0.1.0] - 2026-10-21

### Added

- **Core Recording Hierarchy (`Project` -> `Session` -> `Take` -> `Pass`):** Four-level studio organization with 08:00 local session day rollover, independent `00:00:00.000` (`t = 0`) multitrack `Take` timelines, expandable track-level `PassLane`s (`Rec001` Base Pass and `Rec002-OD` Overdub Passes) for non-destructive comping, `NEW TAKE` / `SPLIT TAKE` range extraction, and built-in session templates (`MicAndGuitar001` 2-channel and `GuitarBassDrumTrio001` 11-channel) plus custom `SAVE TEMPLATE` studio layouts up to 18 channels.
- **30-Minute Retroactive RAM Capture & Live Stereo `Print`:** Lock-free 30-minute rolling RAM ring buffer (`RETRO (SHIFT+R)`) across up to 18 input channels alongside simultaneous 32-bit IEEE float BWF `.wav` stem recording and live post-`Master Bus` 2-track `Print` capture.
- **Dark Heritage Console & Real-Time DSP Rack:** Six studio workspace views (`Mix Console`, `Waveform Timeline`, `Channel Inspector`, `Session Reel`, `Markers & Ranges`, and customizable 58-action `Keymap`) with a reorderable 8-slot per-strip and per-`Subgroup` processor rack (`12-Band Parametric EQ` with Dual-Trace RTA, `VCA Compressor`, `Tape Saturation`, and `Aux Send Tap`), dedicated stereo `AUX 1 REVERB` (partitioned FFT convolution reverb with dynamic `DCY` plate IR rebuild) and `AUX 2 TAPE DLY` returns, `Master Bus` tape/compressor/brickwall limiter with `2-TRK` live printing and `FLAC` & `MP3` `BOUNCE`, automatic Plugin Delay Compensation (`PDC`) with `Low-Latency Monitoring`, and hardware `Roundtrip Loopback Calibration` (`Measure Latency` and `RE-APPLY MEASURED OFFSET`).
- **Sub-Sample Multi-Mic Phase Alignment (`ALIGN Φ`):** GCC-PHAT cross-correlation phase optimizer computing polarity inversion (`Ø`) and microsecond-persisted sub-sample Thiran allpass fractional delay against a reference microphone.
- **24-Bit Lossless `FLAC` & 320 kbps CBR `MP3` `Print`s, `Mixdown`s, and `Stem Bounce`s:** One-click `FLAC PRINT` / `MP3 PRINT` conversion in the `Session Reel` and offline `Master Bus` `Mixdown` / per-track `Stem Bounce` exports with automatic `<ProjectTag>/_Mixes/` indexing for native web browser and mobile playback.
- **`Snapshot`s, `Present Stash` A/B Recall & Federated Google Drive Sync:** Immutable console `Snapshot`s with automatic `Present Stash` live state protection, plus native OAuth 2.0 PKCE Google Drive synchronization featuring `.caverec_project.json` CRDT `Project Cloud Index` discovery, `Linked Remote Project` sharing, `Causal Revision Lineage` conflict protection, and `.caverec_lock.json` `Session Lock` leases with `Read-Only Preview` mode.
- **Cross-Platform Desktop & Headless Distribution:** Native macOS (`aarch64` CoreAudio `.app` bundle), Windows (`x86_64` WASAPI `.exe`), and Linux (`x86_64` ALSA) builds paired with `caverec-headless` and the offline `Cave_Recorder_User_Manual.pdf`.
