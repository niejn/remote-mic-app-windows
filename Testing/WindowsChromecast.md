# Google Chromecast Windows adapter — experimental

Scope: Google Chromecast Voice Remote, VID `18D1` / PID `9450`. Other Google TV devices and compatible remotes are not claimed. This is a local development branch, not a release or hardware acceptance record.

## Chrome dictation preview

Build with `pwsh -File scripts/build-chromecast-preview.ps1` from an x64
MSVC Developer PowerShell with Rust, the Windows SDK and lockfile-pinned pnpm
dependencies available. Successful builds produce a new EXE and
`build-metadata.json` under `target/chromecast-local-preview/`. The settings
identifier is `app.getsayall.remote-mic.windows.chromecast-test`. Diagnostic
logs are under `%LOCALAPPDATA%\SayAllChromecastPreview\Logs`.

1. Exit regular SayAll using its tray menu. Launch the preview, which shares
   the hardware single-instance lock and explains a conflicting launch.
2. Select the paired Chromecast and route SayAll playback to `CABLE Input`.
   Set WeType's microphone to `CABLE Output` and check the WeType voice shortcut
   against the SayAll preset.
3. Click inside the intended Chrome draft, then hold the remote's voice button,
   speak and release. Wait for the finished text before changing focus or tabs.
   Review the draft and send using the page's normal controls. System dictation
   follows the foreground input. This trial uses a single selected draft, with
   no site-specific integration.
4. Use artificial utterances with Chinese, English and sample code identifiers.
   Test away from production sessions. Note the exact artifact digest, Windows,
   Chrome, WeType and firmware versions, phase/error codes, first audio and
   release-to-final-text times. Keep voice recordings, transcript content and
   device paths out of the report.

If a trial fails, record the last successful phase (connection, first PCM,
input method listening, or text in the correct draft) and the failure phase.
Use the tray to exit the preview before starting another build or regular
SayAll. The portable preview does not perform an in-place update.

## Configure and verify ordinary buttons

1. Connect the Chromecast Voice Remote and open the button configuration page.
   The image and selectable keys should match the selected remote, including
   when returning from a temporary disconnect.
2. Enable button mappings. Pick an ordinary key and a gesture, then select
   the keyboard shortcut action. For example, set single click to
   `Shift+Enter` and double click to a different shortcut. Test with a
   disposable draft that can show the shortcut's effect without posting.
3. For a key with triple click configured, verify one tap executes only its
   single action, two taps execute only its double action, and three taps
   execute only its triple action. Test a long hold and release separately,
   including the hold-repeat option for a repeatable action.
4. Test each physical key's down and release, plus any original Windows action.
   A button that sends only infrared or produces no observable HID report
   cannot run a SayAll mapping. Windows may also execute the native action for
   a Bluetooth key. Record the key name, gesture, result and native effect
   without including any device paths.
5. Restart the preview, check the Cast mappings persist, and switch between
   the Cast and Xiaomi remotes to confirm that their button settings stay
   separate and that queued gestures are discarded on a device change.

## Implementation

- The paired-device scan recognizes `Chromecast Remote`, exposes `chromecast` through IPC, and reuses SayAll's WinRT GATT subscription, generation filtering, reconnect, shutdown and WASAPI output paths.
- Chromecast allows the documented ATVV 0.4 and 1.0 capability combinations. Version 1 notifications decode immediately; a sync before stream start survives until first audio. Version 0.4 validates each frame header before decoding, and 8 kHz PCM is duplicated to the existing 16 kHz output path. This simple rate conversion needs listening acceptance. Xiaomi retains its existing frame policy.
- Raw Input accepts Google events only when the pinned VID/PID and the selected
  ready Bluetooth target agree. It recognizes report 1 button indices, report 2
  consumer usages and supported keyboard events. A key uses one report source
  per target session so duplicate delivery cannot turn one press into a multi-click.
- Ordinary Google keys use the shared gesture and action engine with an empty,
  independently persisted default mapping. Triple click adds a 300 ms interval
  between clicks only for keys with that action configured. A disabled mapping
  leaves the original event to Windows. Windows may
  still perform the original action, such as Enter on the center button, so
  check the native effect before relying on a mapping in a real draft.
- Chromecast uses separate start and first-PCM deadlines. Recovery closes the failed session and invalidates its callback generation, so the next recording requires another press. Xiaomi F5 suppression is scoped to the Xiaomi path.
- Xiaomi's optional enhanced capture helper is unavailable for Chromecast. The enable command rejects it, startup reconciliation excludes it, and the UI disables the control. Do not claim full-key support or transplant the Xiaomi helper's hardware selector into a Google device.
- The diagram is an original SVG schematic; no vRemoter branding or pictures were copied.

## Historical automated evidence (2026-11-05)

Standard: LT-TEST-001 1.0.0. Native Rust protocol/unit tests and Vue component/contract tests are the applicable first layers. Existing runners are retained; no shared runner was copied. The shared UI kit is not integrated by this change. Vue tests use jsdom and mocked native IPC; they do not prove native behavior.

- Frontend typecheck + production build: passed.
- Initial targeted frontend checks: 3 files / 142 tests passed. Final full suite: 37 files, 595 passed / 10 skipped. Two obsolete Xiaomi-only copy assertions failed on the first full run and were updated to the actual new copy before the passing rerun.
- Rust formatting: passed. Protocol tests: added for both audio versions, sync ordering, packet validation, report identities and shapes. Compilation first failed because `link.exe` was absent; after importing the newly installed MSVC environment it reached the linker but failed on missing `kernel32.lib` (Windows SDK not yet available). These are environment build failures, not passing Rust tests. Workspace type checking and core tests remain unverified.
- No Computer Use, OS keystroke injection, audio playback, Bluetooth pairing or connection was performed by automated regression.
- EXE build/install, installed lifecycle and all native-device cases below remain deferred until the C++ toolchain is ready and this remote is paired.

## Required native acceptance

1. Pair manually with Windows Bluetooth settings; hold Back + Home to enter pairing mode. Record model/firmware and protocol version without logging device addresses.
2. Select the remote explicitly; verify capabilities and connected model. Start/stop quickly, hold longer than 10 seconds, and verify PCM arrives at the selected CABLE endpoint and the input tool produces text in the intended draft.
3. Test cold first press, 30 repeated dictations, disconnect while speaking, reconnect, sleep/wake, exit while held, and stale-generation notifications. Verify no stuck modifiers or lost draft.
4. Run the ordinary-button matrix above. Check that disabled Cast actions generate no synthetic key and that physical keyboard F5 still reaches Chrome.
5. Verify unknown firmware/report IDs are rejected, two connected remotes remain isolated, and Xiaomi RC001 / RC003 regression still passes independently.
6. Enhanced per-device capture requires a separately reviewed Google implementation and native acceptance; it is not implemented here.

## Chrome preview evidence (2026-11-09)

- Vue: 598 passed, 10 skipped. Type checking and production build passed.
- Windows MSVC: 11 Chromecast-focused tests passed, covering capabilities,
  device identity, timeout stages and F5/keyboard isolation. The mapping
  engine's 31 tests also passed using simulated input.
- Build validation checks the 19 embedded frontend assets and records the EXE
  hash and Windows signature status in `build-metadata.json`.
- A stopped PCM stream does not tell us whether WeType already committed text.
  Only observing the draft counts as successful delivery. With ATVV 0.4,
  long-hold behavior and any need for a keepalive remain native test cases.
- Native Chrome/WeType dictation, paired-device and power recovery, Xiaomi
  cold F5 and enhanced helper retarget timing, and signed installation and
  update lifecycle are deferred. Use an isolated session and exit gracefully.

Current verdict: **development prototype; native functionality unverified**.

## Later local device evidence (2026-11-09)

The prior preview reached ATVV Ready on a reconnect, matched one HID
interface, enqueued PCM on repeated presses, and passed the first-run wizard.
The user reported voice input was available. This confirms the basic device
path on this PC. The previous build had an observation-only button path,
so these records do not establish that any ordinary key runs a mapping.

## Three-byte Report 1 and physical key feedback

- The failing preview saved the enabled center-key mapping but logged no
  gesture or dispatch. The present Windows Consumer Control collection
  exposes a 3-byte input report, ID 1, with usage `0x0041` for OK. The old
  decoder only accepted ID 1 with 2 bytes.
- On an isolated test worker, Windows' HID parser synthesized OK down/up from
  the actual installed descriptor. The production report parser and mapping
  engine produced exactly one recorded `Shift+Enter` and a pair of button
  events. No system input was generated. Run
  `cargo test --locked -p sayall-windows --lib chromecast_native_descriptor_ok_dispatches_shift_enter_and_releases_highlight -- --ignored --nocapture`
  with the device's HID collection present.
- The event JSON printed after `CAST_E2E_EDGES=` was passed unchanged to the
  Vue contract test using `SAYALL_CAST_E2E_EDGE_FIXTURE` with its file path.
  Run `pnpm exec vitest run src/pages/ButtonsPage.cast-contract.test.ts` to
  exercise Tauri's JavaScript event adapter and the actual Vue page with a
  stubbed native endpoint. It verifies center and row illumination, dark
  neighbors, and release. The standalone page suite covers all 14 ordinary
  keys and clearing on disconnect or device change.
- Windows Rust serial regression passed 542 tests with 17 ignored. The
  present-descriptor test passed separately. The active desktop, BLE settings,
  physical radio key transmission and Codex shortcut receipt remain outside
  this test evidence.

Product comparison and the local Whisper boundary are recorded in the
[capability review](../docs/investigations/2026-11-09-sayall-whisper-capability-review.md).

## Ordinary-button diagnostics (2026-11-10)

The `303d3f6` local preview logged a ready voice session, repeated PCM and one
matched Raw Input collection. The persisted OK single-click action was `Enter`,
with mapping enabled. No button gesture or dispatch appeared in that run. The
older log could not distinguish collection enumeration from Windows delivering
an actual packet to SayAll.

The preview writes to `%LOCALAPPDATA%\SayAllChromecastPreview\Logs\sayall-diagnostic.log`.
Read these events in order for the same `generation`:

1. `action=button_flow` starts with an audit of the matched collection count.
   Subsequent changed audits distinguish `accepted_packets` from
   `rejected_paths`, which counts recognized Chromecast paths rejected for the
   current target. `action=first_button_packet` records the first accepted
   packet immediately. Voice readiness is logged separately.
2. `hid_reports`, `decode_failures` and `keyboard_unmapped` identify what the
   listener could decode. `engine_forwarded` counts reports queued to the
   mapping worker. Compare those counts with `map_edges model=chromecast` to
   confirm the worker produced button down/up edges. Identical reports and
   reports from a superseded target may produce no edge.
3. The edge log includes `suspended`. For an active mapping, `map_gesture`
   gives the resolved trigger and `map_dispatch` distinguishes disabled or
   unassigned mappings from a rejected or queued shortcut.
4. `shortcut_queued` means the injection backend accepted the shortcut.
   `global_hook_echo_delta` counts process-wide hook activity during that
   window. Confirm receipt separately in the focused application.

The events omit HID paths, Bluetooth addresses and report payloads. Ordinary
keyboard input is excluded from the Chromecast counters and edge detail.

### Listener restart and preview activation

An earlier listener owned a one-use mapping sender. Stopping and starting the
listener again made it look ready while dropping every message sent to the
mapping engine. A Windows regression starts and stops the message-only
listener twice and verifies that both stops reach the same engine channel.
The test uses no physical keys or system input injection.

Check `source_revision` and `pid` in the startup and input records before
comparing runs. Opening a second EXE while an old instance owns the shared
lock leaves the old listener active. For an existing, configured preview,
`--diagnostic-background` starts the replacement in the tray without changing
its saved startup preference. In this mode a lock conflict is logged without
opening a dialog.

### Shared HID input for the selected Chromecast collection

On the running `947a0e6` preview, the user pressed OK after dictation. The
log showed the voice stream reaching PCM, one matched Consumer Control
collection, and zero accepted or rejected Raw Input packets. The saved action
was `Enter`. The mapping engine had no press to act on.

A Windows probe verified that the exact consumer collection can be opened
read-only with shared access, and that a pending overlapped read can be
cancelled and reaped. The direct reader and Raw Input both support the known
report 1 and report 2 formats. The first decoded press chooses one transport
per report ID until the target generation changes. If its collection is
lost, the engine cancels pending gestures and the same transport must report
a release before it can dispatch again. `kernel_completion` records the
first completed direct read before format filtering, and logs each new report
shape. Separate counters track Raw Input and decoded `direct_reports`.

During the `2f7c850` physical retry, mappings saved successfully and the voice
stream reached PCM. There were no forwarded ordinary button reports or mapping
edges. That build silently skipped non-ID-1 direct reads, so its log cannot
rule those out. A read-only Windows parser check on the installed Consumer
Control collection accepted input report 1 and returned
`HIDP_STATUS_REPORT_DOES_NOT_EXIST` for input report 2. The additional format
support covers another documented firmware layout.

Xiaomi ordinary keys use the existing device-attributed Raw Input stream.
Chromecast shares its gesture and shortcut engine, but needs its own source
of ordinary-button edges. The optional Xiaomi enhanced capture helper is
device-specific. A separate Google capture path would need a real report
trace before it can claim to support the installed device. See CAST-12 in
[the backlog](../TODO.md). Verify the focused application's newline behavior
after confirming receipt of an actual shortcut.

### Mapping editor startup and maximize

In the `e5fa92c` desktop run, the first main document tried state-backed IPC
before Tauri registered application state. Mapping cells remained disabled
and the initial snapshot rejection interrupted page setup. The main WebView
now loads after state registration. Its `document_load` diagnostic includes
`state_managed`. Mapping read failures expose a retry, and canvas geometry
tracks viewport changes even when an IPC call fails. Cards, their arrows and
the voice card use the same measured canvas width.

Click any of the 14 ordinary keys in the illustration or its card to edit the
single press. The individual cells edit the corresponding gestures. A
renderer regression verifies saving a shortcut during a remote reconnect.
Headless Chrome checked pointer hit testing and all 15 arrow-to-card
connections at viewport widths of 1100, 1950 and 1280 pixels. These checks
cover the editor and layout. Physical delivery of ordinary button reports
is tracked independently in CAST-12.

The subsequent `5a47241` field retry recorded four submitted shared HID
reads, zero kernel completions, zero Raw Input packets for the selected
Chromecast, and zero mapping edges or actions across four launches. The
same sample contained 28 first-PCM events and a successful mapping save.
Because this build logs kernel completion before report filtering, the
failure occurs upstream of the SayAll decoder and mapping engine. This
evidence leaves the Bluetooth radio and Windows transport boundary open.

A cache-first WinRT query for the selected device found its HID-over-GATT
service (`0x1812`). The follow-up characteristic query returned `AccessDenied`,
so this path could not even enumerate the input report characteristic.

For CAST-12, use an isolated Windows test host and capture the selected
remote's connection with Microsoft's Bluetooth Virtual Sniffer. Correlate
the connection and input report characteristic before testing one OK press
and release without dictation, then one after dictation. Record only the
sanitized report count and whether both edges occurred. If the trace shows
reports that the public HID interfaces do not deliver, test a read-only
Google-specific report-layer helper with exact device-instance and handle
attribution. If the trace has no input notification, check the remote's
report mode and HID notification subscription before working on a helper.

### Comparing Xiaomi and Chromecast diagnostics

The sanitized local collection covered the six regular SayAll files and the
Chromecast preview log. The Xiaomi-era regular build (`f3f5212`) recorded 850
semantic-edge events and 322 OK shortcut dispatches. Its old records did not
label each event's model. The `5a47241` Chromecast sample had 41 first-PCM
events, five shared-HID submissions, zero kernel completions and zero semantic
edges. The samples cover different times, so the counts establish observed
stages rather than a rate comparison. Present Xiaomi and Chromecast HOGP
parent nodes both used `mshidumdf` version `10.0.26100.9549` and showed no PnP
problem. A normal node is not evidence of report delivery.

The RC003 acceptance trace provides a more specific control. Two OK presses
arrived as two `VK_RETURN` keypresses via Raw Input and Home arrived once as
`VK_HOME`. Enhanced RC003 capture addressed Back and Volume +/−, while
ordinary OK kept its standard Windows route. See the
[RC003 controlled capture](../hardware/RC003/README.md).

In a fresh run, read the following records for the same process and target
generation:

1. `remote_target` identifies the target model, generation, and whether the
   Xiaomi helper target was requested. `registration_readback` identifies
   whether Windows registered each Raw Input collection to the listener.
2. `window_flow` counts messages and failures before attribution. It counts
   deliveries to the listener as a whole. `button_flow` then counts only the
   selected model's routed reports, decode results, and forwarding outcomes.
3. For Chromecast, `direct_reader_binding` links the generation to a
   process-local `reader_id`. `shared_hid_open` describes the verified
   collection, and `shared_hid_read` records submission, bounded pending
   snapshots, kernel completion before decoding, and terminal counters.
4. `shortcut_settings` identifies the configured model, `map_edges` and
   `map_gesture` show decoded input, `map_dispatch` gives the gate outcome,
   and `map_shortcut` records backend acceptance and elapsed time. Confirm
   the focused application's response independently.

The added diagnostics record aggregate counts, stable button and gesture
labels, and numeric error codes. They omit raw packets, keyboard input text,
device addresses, interface paths, audio, and application window titles.

## One-shot local Whisper dictation (2026-11-10)

In Reflections, open Local Whisper Transcription, select the verified Whisper
CLI and model, and arm the next Chromecast utterance. The preview keeps the
armed capture in memory. A normal stop hands decoded 16 kHz mono PCM to the
local engine, while cancellation, disconnect or an expired capture discards
it. The completed text is an editable SayAll draft. Copying it is explicit.
Optional local terminology rules apply literal replacements and spoken text
snippets, with one-step undo while the modified draft remains untouched.

- The Windows native capture regression feeds synthetic ATVV into the decoder
  and verifies a single PCM handoff, timeout, bounds and stale-session isolation.
- The host smoke test feeds synthetic Mandarin PCM to the real pinned Whisper
  v1.9.1 x64 CPU engine and multilingual `base-q5_1` model. It checks the ready
  draft and temporary WAV cleanup. A 5.6-second fixture transcribed in about
  1.1–1.5 seconds after engine preparation, with one recognition error.
- The frontend regression covers cancellation, late results, existing draft
  edits and terminology apply/undo. It uses simulated IPC.
- Physical remote timing and same-subscription ATVV ordering are native
  acceptance cases. Chrome draft binding and Codex shortcut receipt have
  separate acceptance criteria.

## Vendor key transport — HCI capture verdict (2026-11-10)

> Superseded in part by the 2026-11-12 handle-ownership investigation below.
> The identification of `0x0029` as a Google vendor-service characteristic and
> the resulting property-cache mismatch verdict were incorrect. Preserve the
> observations below as historical records, not as the current root cause.

Microsoft Bluetooth Virtual Sniffer (BTP 1.14.0, `btvs.exe -Mode Wireshark`)
captured the live HCI stream while the preview was connected. Two labeled
button sessions plus one voice press were recorded; the pcap evidence is
summarized below (packet payloads sanitized to codes and handles only).

- **The remote never sends HID input reports to this Windows host.** Across
  the entire capture the only notifying handles were battery (`0x001d`,
  level 99–100), the key-event stream (`0x0029`), ATVV audio (`0x003c`) and
  ATVV control (`0x003f`). Raw Input and the shared HID reader observing zero
  packets is therefore expected and permanent for this pairing; the CAST-12
  idea of a Google report-layer Helper has nothing to capture.
- **Ordinary keys ride the vendor key service.** Every press produced one
  8-byte notification on handle `0x0029` — first byte key code, `0x00` for
  release — always paired with a `StreamStopped` (`[00 02]`) control
  notification. A 19-press labeled session mapped the codes exactly onto the
  legacy report-1 index table already decoded in `raw_input.rs` (1=Power,
  3=Up, 4=Down, 5=Left, 6=Right, 7=OK, 8=Mute, 10=Home, 11=Back, 12=Vol+,
  13=Vol−, 14=YouTube, 15=Netflix, 17=Input). The voice key is not on this
  channel; it uses the ATVV control stream as before.
- **Service identity.** Windows enumerates the notify-capable characteristic
  as `D343BFC5-5A21-4F05-BC7D-AF01F617B664` inside service
  `{D343BFC0-5A21-4F05-BC7D-AF01F617B664}` (same UUID base as ATVV, five
  characteristics, exactly one notify-capable). The ATVV service itself
  exposes only transmit/audio/control, and transmit (`0xAB5E0002`) is
  write-only per Windows properties — subscribing it fails with
  "特征不支持 Notify 或 Indicate".

### Implementation state

Commit `fe84680` discovers the key service (uncached), picks the
notify-capable characteristic by property (excluding the known ATVV UUIDs,
falling back to the ATVV service for future firmware), subscribes it as a
`Transmit` worker channel, decodes the 8-byte reports via
`decode_chromecast_vendor_key`, and forwards edges to the mapping engine as
a `Vendor` source with the existing per-key single-source arbitration.
Session cleanup unsubscribes and closes the retained service
(service+characteristic+token triple, mirroring the battery subscription —
dropping the `GattDeviceService` kills WinRT notification routing).

### Open firmware question (blocks live button acceptance)

Before any host CCCD write, the remote streamed key notifications
unconditionally (nobody was subscribed during the captures). After the first
explicit `CCCD=Notify` write on `D343BFC5`, key notifications stopped while
control/audio kept flowing: the app then observed only `[00 02]` shadows per
press and zero `direction=K` packets. Suspected firmware behavior: the CCCD
write (or the app-restart churn around it) disables the default-on notify.
Next evidence steps: re-pair the remote with a capture running to reset the
bond store and observe the fresh default, then decide between a listen-only
subscription (register `ValueChanged` without writing the CCCD) and
re-writing the CCCD after connect. Native button acceptance (CAST-09 matrix)
remains blocked on this question.

### Cache-mismatch closure (2026-11-10, evening)

The full-day evidence chain, final state:

- The remote streams key notifications on over-the-air handle `0x0029`
  unconditionally (28 further notifications captured at 20:08 while no host
  subscription mapped to that handle).
- Windows subscribes our candidate at CCCD `0x0037` (cached table), receives
  the `0x0029` notifications at the stack level (btvs sees them on the same
  connection as the app's audio/control traffic) and drops them — no WinRT
  `ValueChanged` is ever raised. The `Uncached` queries never hit the air
  (zero ATT discovery in every captured reconnect), so the property table
  cannot self-correct from inside the app.
- Widening the subscription to every Notify/Indicate candidate of the key
  service does not help: the cached table marks exactly one characteristic
  (`D343BFC5` at `0x36/0x37`) as notify-capable and has no notify entry at
  the live key handle.

**Verdict for this machine:** a Windows GATT property-cache/table mismatch
localized to the key-event service (ATVV and battery handles all match the
live table). No public WinRT API forces re-discovery, and raw handle-level
ATT is not reachable from an app. **User-side reset:** remove the device,
restart Windows (a radio toggle or re-pair alone did not rebuild the table),
then re-pair — a fresh pairing builds the cache from the live attribute
table, where the subscribed candidate should be the real key handle. This
reset and a post-reset capture remain the outstanding verification step;
the pcap evidence lives at
`artifacts/cast-vendor-key-evidence-2026-11-10.pcap`.

## Local x64 test executable (2026-11-07)

Built the experimental branch at `409d2be` with Tauri's debug portable build and a separate application identifier for its settings. The build omits the enhanced capture payload and updater artifacts. The EXE is unsigned.

- `target/chromecast-local-preview/SayAll-Chromecast-Windows-x64.exe`
- SHA-256 `06a958e7f18be597295dec5a0dc0c9647ee146a3ebf318eadf1feb6c4b53a1f0`
- The frontend embed verifier found all 19 assets. The native test filter `cargo test --locked -p sayall-core -p sayall-windows --lib chromecast` passed all 5 selected tests.

The test executable is ready for manual trial. Windows pairing, physical buttons, microphone streaming and the route to the input method still require hardware acceptance.

### Deep-clean reproduction (2026-11-10, final)

A scorched-earth local reset reproduced the mismatch on a freshly built
table: all remote device nodes removed (pnputil), the per-device
`BTHPORT\Parameters\Devices\<addr>` registry key deleted, then re-pair
(Back+Home). The new pairing still subscribed only the cached
notify-capable candidate (`D343BFC5`) and still received zero vendor-key
notifications while voice/audio/control/battery worked. Conclusion: on
this host the mismatch is not a stale cache — Windows' freshly built
property table for this firmware does not match the remote's runtime
notify handle (key service region). Local repair options are exhausted;
macOS tolerates the same firmware because CoreBluetooth re-discovers and
subscribes by UUID on every connect. Next decisive step for the product:
verify on a second Windows machine (the preview EXE is self-contained);
if it reproduces there too, the only remaining in-app avenue is a
Google-specific report-layer helper performing raw ATT access.

## 按键句柄归属取证（2026-11-12）

本节修正上文历史归因：**空中 `0x0029` 属于标准 HID 服务，与 Windows
缓存中的服务范围一致**。此前把它称为 Google 私有键服务、据此认定缓存错位，
证据不足且被本轮发现包否证。这里只验证协议与元数据，未完成普通按键功能验收。

环境：Windows 11 build 26300，遥控器固件 `26.2`（Firmware Revision `0x2A26`），
BTP 1.14.0、btvs 文件版本 10.0.25146.1001、tshark 4.6.9。
取证文档来源为 `docs/chromecast-key-handle-capture` 的 `4bff2f3`；结果分支以
`chromecast-windows-integration` 的 `b2a11e8` 为基线，未改产品代码。
本次采集时 SayAll 已通过正常退出信号退出，进程数读回为零。
Chromecast 预览版未启动，因此“运行预览版后的语音/按键阶段”为 `deferred`；
不能将此前普通 main 安装版的本地测试扩大为 Chromecast 预览验收。

### 实际执行与证据边界

1. **步骤 1：`deferred`（历史文件）；`passed`（新文件解析）。**
   在本机仓库、已检查的代码及用户文件目录中未找到
   `cast-vendor-key-evidence-2026-11-10.pcap`。用户在 BTVS 已接通 Wireshark 后
   重新配对，报告完成确定/主页/返回各三次按键；第一轮另存为本机
   `artifacts/chromecast-handle-evidence-20261112/pairing-round1.pcapng`。
   原始包含设备身份及配对数据，不提交。脱敏的帧号、原始 ATT 发现项和 Map
   见 [机器可读证据](evidence/chromecast-handles-20261112.json)。
2. **步骤 2：`passed`。** 只读 WinRT `Cached` 探针在重新配对前、后各执行一次。
   两次均发现 10 个服务；HID `0x001F–0x002B` 的特征枚举为 `AccessDenied`；
   Google 服务 `0x002C–0x0037` 五个特征全部列出，AttributeHandle 分别为
   `0x002D/002F/0031/0033/0035`，仅 BFC5 为 Notify。
   不读取任意特征值、不注册通知、不写 CCCD，服务与设备均释放。
3. **步骤 3：`passed`（发现、Reference、Map）；按键通知仍未验证。**
   第一轮共 12,625 包，214 个 ATT 包；主发现链 208 包，另一个临时连接 6 包。
   主服务发现请求/响应 7/6，特征 Read By Type 请求/响应 47/27，
   描述符 Find Information 请求/响应 10/10。Write Request `0x12`、
   Write Command `0x52`、Notification `0x1B` 均为零。
   第一轮 Full Packet Logging 的实际启用状态未确认，不能由零通知归因。
   第二轮在用户手动点击 Full Packet Logging 后通过新端口直接采集 180 秒，
   文件为本机 `keys-full-logging.pcapng`，tshark 实际记录 12 包（6 HCI_CMD、
   6 HCI_EVT），零 ACL/ATT。用户报告完成九次按键；由于缺少 ACL 阳性对照，
   本轮有效按键采集为 `failed`，不能将其零通知解释为设备不发数据。
   中途 Wireshark 重连出现 socket refused，重复 BTVS 实例出现 bind failed；
   原始第一轮文件保持不变，最终使用新空闲端口接通命令行采集，没有再次配对。
4. **步骤 4：`passed`。** 重新配对前后只读枚举全部 26 个 present HID 接口，
   打开和属性查询失败均为零。目标仅一个 TLC：UsagePage=`0x000C`、Usage=`0x0001`，
   `InputReportByteLength=3`，17 个 ButtonCaps 全部 Report ID 1，ValueCaps 为零。
   未发现厂商自定义页集合。旧 API 未暴露每项 ButtonCap 的位宽，没有将 17 项
   usage 相加冒充报告长度。未执行输入读取、写报告或 Raw Input 动作验收。
5. **步骤 5：`deferred`。** 公开 PnP 诊断元数据定位到 `mshidumdf` /
   `WUDFRd` / `hidbthle.inf`，HostPid 对应 WUDFHost；该宿主同时承载
   Chromecast、RC003 和另一个 HID。现有探针只接受独占 RC003 宿主，不能直接
   套用或把任意 IOCTL 输出归因到 Chromecast，因此未注入。须先建立按设备
   请求/句柄来源的过滤，再观察异步完成。零事件不能证明“到宿主之前丢弃”。

本机执行的主要命令（探针仅保留在被忽略的本机 artifacts 目录）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File artifacts/chromecast-handle-evidence-20261112/probe-gatt-cached.ps1
python artifacts/chromecast-handle-evidence-20261112/probe-hid-caps.py
tshark -G fields
tshark -r <pcap> -T fields -e _ws.col.Protocol
tshark -r <pcap> -Y btatt -T fields -e btatt.opcode
tshark -r <pcap> -Y "btatt.opcode==0x11 || btatt.opcode==0x09 || btatt.opcode==0x05" -T jsonraw -j btatt
```

本机已核对 `btatt.opcode/handle/value/uuid16` 均存在。但 tshark 的自动
`service_uuid16` / `characteristic_uuid16` 上下文注释在部分发现响应中滞后一项，
因此归属根据 **原始 ATT PDU** 独立解析，不根据这些注释字段推断。

### 七条事实

1. 主服务完整空中表：

   | UUID | 起始 | 结束 |
   |---|---|---|
   | 1800 | 0001 | 0007 |
   | 180A | 0008 | 001A |
   | 180F | 001B | 001E |
   | 1812 | 001F | 002B |
   | D343BFC0-5A21-4F05-BC7D-AF01F617B664 | 002C | 0037 |
   | AB5E0001-5A21-4F05-BC7D-AF01F617B664 | 0038 | 0040 |
   | 54534542-5157-4854-2053-492049415447 | 0041 | 0049 |
   | 01BF | 004A | 004C |
   | FE59 | 004D | 0055 |
   | FF01 | 0056 | 005C |

2. 帧 12189 主服务 PDU=`11 06 1f 00 2b 00 12 18`；帧 12405 的
   特征项=`28 00 12 29 00 4d 2a`：声明 `0x0028`，值 `0x0029`，
   UUID `0x2A4D`，属性 `0x12`（Read|Notify），所属 HID `0x1812`。
3. 帧 12414：`0x002A` 是 `0x2908` Report Reference，`0x002B` 才是
   `0x2902` CCCD。帧 12417 读取 CCCD 得到 `01 00`，即读取时 Notify 位已启用。
   本轮无写包，启用者与启用时刻**未取得**；无写不等于无人订阅。
4. 帧 12420 读取 `0x002A` 得到 `01 01`，为 Report ID 1/Input。
5. 帧 12426 从 `0x0025` 一次读出完整 57 字节 Report Map，无 Read Blob：

   ```text
   05 0c 09 01 a1 01 85 01 0a 9e 01 09 cd 09 42 09 43
   09 44 09 45 09 41 09 e2 0a 21 02 0a 23 02 0a 24 02
   09 e9 09 ea 09 77 09 78 09 79 09 89 15 01 25 11 95
   02 75 08 81 00 c0
   ```

   `ReportSize=8`、`ReportCount=2`、Input Array，即两个 8 位数组槽，载荷 16 位；
   Windows 加一个 Report ID 字节后为 3，与 HID caps 一致。帧 12411 的静态
   Read Response 另返回 8 个零，这不是按键通知，长度差异仍未解释；不能把历史
   8 字节通知直接当作 Map 声明的同一输入报告。
6. 第一轮全部 `0x0029` 通知数为零；用户报告的按键阶段没有逐键时间标签，
   不伪造各键计数。SayAll 运行阶段未执行。
   第二轮同样为零，但只有 12 个 HCI 命令/事件，不具备通知阴性结论的采集充分性。
7. 本轮没有通知，逐条通知长度与首字节**未取得**。

### 判定与后续边界

命中手册的“HID 区间 + ID 1/Input”一行，撤回 ADR 0004 的私有服务归属及
缓存错位解释。它**尚不能证明报告已经交给 HID 驱动或问题一定出在未上交**。
未注册 TLC 的解释没有得到支持：当前只有应用已覆盖的 Consumer Control 集合。
Helper 是否可行仍为 `deferred`，须有准确设备过滤与实际报告的阳性证据。
产品代码未修改，RC001/RC003、Chromecast 普通按键与语音功能均未据此宣称通过。
