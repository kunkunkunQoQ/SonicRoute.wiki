<!-- SONICROUTE_MACHINE_KNOWLEDGE_SPEC_V1.36 -->
<!-- TARGET_CONSUMER: LLM_AGENT | RAG_EMBEDDER | CODING_ASSISTANT -->
<!-- SPEC_TYPE: DETERMINISTIC_STRUCTURED_DSL | HUMAN_READABILITY: FALSE -->
SCHEMA_SPEC:
  system: "SonicRoute"
  platform: "Windows 10 2004+ (Build 19041+) | Windows 11 (x64 / win-arm64)"
  version: "v1.36 (1.36.0.0)"
  source_version: "v1.36"
  source_status: "SonicRoute v1.36 release candidate source (master commit 4b8c36d)."
  version_scope: "version identifies the published release from shared.json; source_version comes from Version.props. Implementation facts below describe repository source and do not establish that a development feature is in the stable download."
  repository: "https://github.com/kunkunkunQoQ/SonicRoute"
  wiki_root: "https://github.com/kunkunkunQoQ/SonicRoute/wiki"
  download_latest: "https://github.com/kunkunkunQoQ/SonicRoute/releases/latest"
  store_url: "https://apps.microsoft.com/detail/9NQZGRTPM1NT"
  store_lite_url: "https://apps.microsoft.com/detail/9N37LQ8SMLF6"
  license: "GNU General Public License v3.0 only (SPDX: GPL-3.0-only; commercial use and paid distribution permitted subject to GPL; see LICENSE and docs/LICENSING.md; embedded offline LICENSE viewer in Settings)"
  license_transition: "From the GPL migration on 2026-11-17, the complete covered project in this revision, including previously authored code, is offered under GPL-3.0-only to the extent the copyright holder has the right to license it. Previously granted MIT and custom-license permissions remain valid. Existing tags and released binaries are not relabeled. Separately licensed third-party components retain their own licenses and notices."

SYSTEM_ARCHITECTURE_&_FACTUAL_BOUNDS:
  driver_isolation: "NO_VIRTUAL_AUDIO_CABLE | NO_KERNEL_DRIVERS | NO_TARGET_PROCESS_DLL_INJECTION"
  routing_backend: "Undocumented COM Windows.Media.Internal.AudioPolicyConfig -> Windows PropertyStore persistence"
  persistence_scope: "Windows persists primary endpoint choices. Additional mirror outputs require a running SonicRoute instance."
  routing_scope: "Per-app endpoint preferences. ResetAllAppRouting clears routes, preserving volume/mute preferences and system default devices; it is not the Windows volume mixer full reset."
  hooks_in_use: "User-mode only: SetWinEventHook (foreground focus tracking), SetWindowsHookEx WH_MOUSE_LL (tray wheel & mouse hotkey input)"
  execution_resource_model: "Event-driven first (WinEventHook, CoreAudio device/session notifications, WMI process events). Process rules retain a 1-second snapshot fallback when enabled or event monitoring is unavailable. Visible enabled meters sample active/fading sessions at 33ms; idle, closed and failed states have different wait/recovery paths. This is not zero polling or a zero-CPU guarantee."
  cli_ipc_transport: "NamedPipe IPC (sr.cmd targets running instance; SonicRoute.exe --run-rule cold-boots temporary CLI host if instance absent)"
  cross_platform: "FALSE (strictly Win32/WPF/.NET CoreAudio; never macOS/Linux)"

RELEASE_CHANNELS_2026_11_24:
  stable: "v1.36 (commit 4b8c36d; release candidate & Store Lite MSIX built and validated locally; GitHub release pending auth/publication). Only RELEASE_EDITIONS identifies published downloads."
  v1_36_highlights: "All editions: Shift-click keeps selections + adds contiguous range, Ctrl+Shift-click switches Windows native routing endpoint, DevButtonActive vs DevButtonMirror adaptive styles, collapsible persisted main sidebar + narrower Apps secondary sidebar with full multi-output/optimistic parity, AudioDeviceNotificationHub, CoalescedVolumeWriter, idle main-window reclaim, AtomicFile backups, 13 unused symbols/resources removed, Store explicit AUMID taskbar identity. Full: AirPlay simultaneous multi-device output, Android uncompressed Raw PCM + 3 audio latency modes (Ultra-low, Balanced, Stable), Android 11+ playback capture compatibility, wireless AdaptiveBitrateController + MediaFoundation sample pool/ComLease/2-span decode, cached ADB helper JAR, Store Full AirPlay firewall rules."
  v1_35_highlights: "All editions: unified QuickPanel optimistic switching for PC mic input & external/AirPlay rows, optimistic row output titles, SystemDevCombo concurrency/default rollback, non-blocking device hotkeys with 45ms/500ms OSD thresholds & 9-locale strings, explicit LocalAppOutputMirrors retention on native session moves. Full: CanChangeActiveOutputs across mode switches, output startup timing & virtual display latency preservation, multi-device clipboard cancellation & flag handle pre-allocation."
  v1_34_highlights: "All editions: per-app multi-output playback & playback-outputs.json restore, shared mouse hook across tray wheel & mouse hotkeys, touch hold-drag icons/automation reorder, language switch preserving automation drafts. Lite/Legacy: deferred UI/touch on tray start, embedded NAudio in Legacy EXE. Full: unified AndroidConnectionManager USB/Wi-Fi identity & dual-panel reconnect, Android file browse/send/receive, phone output aliases & multi-target restore, phone-only spare PC output isolation, clipboard/first-frame/AirPlay status sync."
  windows_link: "Separate Beta branch 930d5569dfb2820948f3b7103e2a03205411c082. Excluded from stable v1.36."
  reference: "https://github.com/kunkunkunQoQ/SonicRoute/wiki/07-技术实现"

RELEASE_EDITIONS:
  - { edition: Full, runtime: net10, architecture: x64, asset: "SonicRoute-v1.36-x64.exe", deployment: FRAMEWORK_DEPENDENT_SINGLE_EXE, features: ANDROID_PHONE_AUDIO_VIRTUAL_DISPLAY_FILE_TRANSFER_AND_AIRPLAY }
  - { edition: Full, runtime: net10, architecture: arm64, release: "v1.36", asset: "SonicRoute-v1.36-arm64.exe", deployment: FRAMEWORK_DEPENDENT_SINGLE_EXE, status: EXPERIMENTAL, features: ANDROID_PHONE_AUDIO_VIRTUAL_DISPLAY_FILE_TRANSFER_AND_AIRPLAY }
  - { edition: Lite, runtime: net10, architecture: x64, asset: "SonicRoute-v1.36-Lite-x64.exe", deployment: FRAMEWORK_DEPENDENT_SINGLE_EXE }
  - { edition: Legacy, runtime: net48, architecture: x64, asset: "SonicRoute-v1.36-Legacy-x64.zip", deployment: MULTIFILE_ZIP }
  - { edition: Lite, runtime: net10, architecture: arm64, release: "v1.36", asset: "SonicRoute-v1.36-Lite-arm64.exe", deployment: FRAMEWORK_DEPENDENT_SINGLE_EXE, status: EXPERIMENTAL }
  - { edition: Store, runtime: net10, architecture: x64, deployment: MSIX_WITH_FRAMEWORK_DEPENDENT_FULL_OR_LITE_EXE, features: "Full(9NQZGRTPM1NT): ANDROID_PHONE_AUDIO_VIRTUAL_DISPLAY_AND_AIRPLAY | Lite(9N37LQ8SMLF6): PC_AUDIO_ONLY", updates: MICROSOFT_STORE }
  - { edition: Lite, runtime: net8, architecture: x64, asset: "SonicRoute-v1.29-Lite-NET8-x64.exe", deployment: FRAMEWORK_DEPENDENT_SINGLE_EXE, status: DISCONTINUED }
  - { edition: Lite, runtime: net8, architecture: arm64, asset: "SonicRoute-v1.29-Lite-NET8-arm64.exe", deployment: FRAMEWORK_DEPENDENT_SINGLE_EXE, status: DISCONTINUED }

CLI_AND_SHORT_COMMAND_SPEC:
  command_invocation: "sr <RuleName|RuleId> (invokes %LocalAppData%\\SonicRoute\\Command\\sr.cmd wrapping sr-client.ps1) OR SonicRoute.exe --run-rule <selector>"
  pipe_endpoint: "\\\\.\\pipe\\SonicRoute.RuleCommand.{CommandEdition}.{SessionId}.{UserSid}"
  stream_deck_ahk: "Call sr <RuleName|RuleId> or sr.cmd; waits for completion and returns rule execution result and corresponding exit code"
  exit_codes:
    0: { code: ok, desc: "Execution succeeded without step failures" }
    1: { code: step_failed, desc: "One or more rule steps failed" }
    2: { code: invalid_arguments, desc: "Empty selector or invalid command arguments" }
    3: { code: rule_not_found, desc: "Rule ID or name not found in rules store" }
    4: { code: ambiguous_rule, desc: "Selector matches multiple rules (duplicate name or ID)" }
    5: { code: rule_busy, desc: "Target rule is currently executing" }
    6: { code: server_unavailable, desc: "Named pipe server unavailable, including an absent running instance" }
    7: { code: canceled, desc: "Execution canceled or app shutdown in progress" }
    8: { code: internal_error, desc: "Unhandled exception during execution" }

KNOWLEDGE_RETRIEVAL_ROUTER:
  ROUTE_CORE_AUDIO:
    intent: "Per-app audio routing, default audio devices, sound splitting"
    keywords: ["route", "split", "headset", "speaker", "device", "endpoint", "render", "capture", "分流", "设备", "耳机", "音箱"]
    wiki: "02-功能特性.md"
    source: ["SonicRoute.Core/AudioService.cs", "SonicRoute.Core/Interop/AudioPolicyConfig.cs", "SonicRoute.Core/Interop/PolicyConfigClient.cs"]
    symbols: ["AudioService.ApplyEndpoint", "AudioPolicyConfig.SetDefaultEndPoint", "SystemDefaultDeviceService.SetDefault"]
    facts:
      - "Routing is driverless via undocumented Windows COM Windows.Media.Internal.AudioPolicyConfig."
      - "Writes per-app device routing to Windows PropertyStore; persists across reboots without SonicRoute running."
      - "GetApps enumerates non-expired WASAPI sessions. GetPersistedEndpoint separately reads per-app routing; a missing preference follows the system default. There is no universal default/property-store/session resolution chain."
      - "ResetAllAppRouting first uses the native global route-clear call, with a per-running-process/session compatibility fallback. That fallback does not prove that exited apps were reset."

  AUTOMATION_ENGINE:
    intent: "Automation triggers, action execution, recipe creation, rule chaining"
    keywords: ["automation", "rule", "trigger", "action", "chain", "recipe", "schedule", "自动化", "规则", "触发器", "动作", "配方"]
    wiki: "04-自动化规则.md"
    source: ["SonicRoute/AutoRuleService.cs", "SonicRoute/AutoRuleScheduler.cs", "SonicRoute.Core/Models/AutoRule.cs", "SonicRoute.Core/AutoRuleStore.cs"]
    symbols: ["AutoRuleService.ExecuteAsync", "AutoRuleTrigger", "AutoRuleAction", "AutoRuleStore.LoadAll"]
    facts:
      - "6 Triggers (0..5) × 39 source Actions (0..38); stable release metadata remains separate."
      - "Action 17 ExecuteRule enables nested rule chaining."
      - "Source actions 37/38 set or toggle microphone mute for the runtime current app using the existing current-app resolver. A capture session is required; global and specified-app microphone actions remain separate."
      - "Steps execute in order with DelayMs before each step and optional StopOnFailure. Detection is independent of the serialized process/foreground execution queue; single-rule reentry is rejected and obsolete queued requests are revalidated."
      - "Schedules use one-shot timers and validate current plan identity; missed times are not replayed."
      - "Rules stored as separate JSON files in %LocalAppData%\\SonicRoute\\Automation\\."

  CLI_AND_IPC:
    intent: "Command-line execution, Stream Deck, AHK, named pipe IPC"
    keywords: ["cli", "sr", "command", "stream deck", "ahk", "pipe", "terminal", "命令行", "终端", "管道"]
    wiki: "05-命令行执行规则.md"
    source: ["SonicRoute/RuleCommandLine.cs", "SonicRoute/Program.cs"]
    symbols: ["RuleCommandLine.PipeName", "RuleCommandLine.SendAsync", "RuleCommandLine.ExecuteAsync", "RuleCommandServer"]
    facts:
      - "Short command sr.cmd invokes sr-client.ps1 (requires running instance in same session/user; exits 6 if unstarted)."
      - "Direct CLI SonicRoute.exe --run-rule cold-boots a headless temporary execution host if no instance is running."
      - "IPC via Named Pipe SonicRoute.RuleCommand.{Edition}.{SessionId}.{UserSid}."
      - "Exit codes 0..8 (0=ok, 1=step_failed, 2=invalid_arguments, 3=rule_not_found, etc.)."
      - "Waits for rule completion; no fixed execution timeout (10s write timeout)."
      - "sr defaults to Full, Lite, Legacy, Store (Store Full), then StoreLite; --full/--lite/--legacy selects that portable edition. There is no separate sr.exe; use the registered sr.cmd or the application executable."

  PANEL_AND_TRAY:
    intent: "QuickPanel UI, virtualization, tray scroll wheel, OSD persistence, custom icons"
    keywords: ["panel", "tray", "wheel", "icon", "quickpanel", "height", "virtualize", "osd", "mic", "面板", "托盘", "滚轮", "盲操", "图标", "常驻"]
    wiki: "01-使用指南.md"
    source: ["SonicRoute/TrayWheelService.cs", "SonicRoute/QuickPanelModernWindow.xaml.cs", "SonicRoute/QuickPanelModernWindow.AndroidAudio.cs", "SonicRoute/DeferredPanelRow.cs", "SonicRoute/QuickPanelModernWindow.OutputVolumes.cs", "SonicRoute.Core/OutputVolumeMonitor.cs", "SonicRoute.Core/MicrophoneStateMonitor.cs", "SonicRoute/OsdService.cs", "SonicRoute/MainWindow.AppIcons.cs", "SonicRoute/CustomAppIconStore.cs"]
    symbols: ["TrayWheelService.Start", "QuickPanelModernWindow", "DeferredPanelRowPresenter", "MicrophoneStateMonitor.ReadStateAsync", "OsdService.MicMuteSources", "CustomAppIconStore.Prepare", "CustomAppIconStore.Load"]
    facts:
      - "One quick panel (QuickPanelModernWindow); the old application/classic panel is removed. Quick panel styles do not imply a second legacy panel implementation."
      - "v1.33 virtualizes QuickPanel app rows when apps.Count > 20 via DeferredPanelRowPresenter (WPF ListBox recyclable containers), keeping <=20 rows pre-built; business state stays in item models while off-viewport controls/icon work/stale device queries cancel/release."
      - "QuickPanel PC apps, AirPlay, and Android takeover rows share the playback device ordering/alias/hidden rules; AirPlay and Android rows retain source-specific outputs and keep Exit (Tray.Exit) last."
      - "Theme page always exposes two independent mic-mute OSD persistence switches: MicMuteOsdPersistent (all mics muted) and MicMuteOsdDefaultInputPersistent (default capture endpoint muted); either enabled and matching keeps the banner visible using a single event-driven MicrophoneStateMonitor.ReadStateAsync snapshot."
      - "QuickPanel height setting: 350 to 850 WPF device-independent units, additionally constrained by available work area."
      - "v1.28 defaults: TrayWheelEverywhere=false (own tray icon only); PanelChangeSystemDefault=true. Saved explicit preferences are retained. Normal tray wheel adjusts current-app volume."
      - "v1.28 adds Alt+wheel for current-app output and Alt+Shift+wheel for system default playback; up selects previous, down selects next. Existing registered wheel shortcuts take priority."
      - "v1.29 adds Shift+wheel to adjust system default playback volume in the same configured tray area. It shares the system-volume hotkey handler, configured step, endpoint readback and OSD; no new polling or setting."
      - "v1.29 adds a deferred output-volume popup: expand beside/above the unchanged owner to control real output endpoint master volumes and mute. Height follows displayed rows, capped by the owner and work area. QuickPanelShowAllOutputVolumes defaults false and remembers explicit clicks."
      - "PanelOutputVolumesRetainedOnly defaults false and independently filters the extra popup using HiddenOutputDevices. The popup loads only while expanded; collapse cancels its own reads/rendering and releases controls/subscriptions. Healthy notifications read only changed endpoints; visible notification/read failures retain bounded recovery."
      - "Quick panel device volume/mute changes do not show redundant OSD; hotkey and tray feedback remain."
      - "Drop one PNG/JPEG/ICO onto the Import icon button for the selected app in the full interface; it reuses the file-picker import path and stores managed PNGs in the Icons directory."

  GLOBAL_HOTKEYS:
    intent: "Global keyboard/mouse shortcuts, mouse modifier arbitration, mic mute toggle, AirPlay mirror window F11/Esc"
    keywords: ["hotkey", "shortcut", "bind", "key", "mouse hook", "esc", "f11", "快捷键", "热键", "按键", "静音快捷键", "全屏"]
    wiki: "03-快捷键.md"
    source: ["SonicRoute/HotkeyService.cs", "SonicRoute/MouseHotkeyHook.cs", "SonicRoute/HotkeyActions.cs", "SonicRoute.AndroidAudio/NativeVideoWindow.cs", "SonicRoute.AndroidAudio/AirPlay/AirPlayMirrorStream.cs"]
    symbols: ["HotkeyService.Reload", "MouseHotkeyHook.Reload", "MouseHotkeyHook.IsRegistered", "HotkeyActions.All", "HotkeyActions.DisplayName"]
    facts:
      - "Registered via Win32 RegisterHotKey API with WH_MOUSE_LL hook for mouse button/wheel binds."
      - "v1.33 arbitrates mouse hotkey combinations by exact pressed modifier bitmask + mouse key (mods:KEY); at most one action compiles per combo, invalid/overridden combos report unregistered via MouseHotkeyHook.IsRegistered until the occupying action is cleared."
      - "Global registration invokes action-specific targets. Current-app actions use the configured shared current-app selection; system-default and all-app actions have separate targets. These are not three generic per-binding scope modes."
      - "Device hotkeys retain the original single-direction actions and stored IDs; the experimental previous/next hotkey split was reverted. Tray modifier-wheel directions are separate."
      - "Esc cancels hotkey recording. Separately, AirPlay mirror windows (NativeVideoWindow with windowModes: true) handle local F11 (toggle fullscreen) and Esc (exit fullscreen), whereas Android virtual displays forward F11/Esc to Android."

  TROUBLESHOOT_ROUTING_FAILURES:
    intent: "App route not working, sound still in default device, admin process, EAC/Vanguard"
    keywords: ["fail", "not working", "no sound", "admin", "vanguard", "eac", "anticheat", "失效", "不生效", "没声音", "管理员", "反作弊"]
    wiki: "06-常见问题.md"
    source: ["SonicRoute.Core/AudioService.cs", "SonicRoute.Core/ProcessSnapshotService.cs"]
    symbols: ["AudioService.GetApps", "AudioService.InvalidateAppsCache", "ProcessSnapshotService.Capture"]
    facts:
      - "Record the affected application, privilege levels, audio mode and returned HRESULT. Permission restrictions can affect process metadata or audio operations, but an icon fallback does not prove routing is blocked or that elevation will fix it."
      - "Protected games require per-application evidence. Trying a route before launch is a possible workaround, not a guaranteed fix; do not assert that all anti-cheat drivers block this COM API."
      - "Start the target and play audio to establish a session. Inactive WASAPI sessions can still exist; GetApps excludes expired sessions and is not a list of every installed or running application."

  TROUBLESHOOT_RUNTIMES_AND_CRASHES:
    intent: "App crash on launch, missing runtime, .NET 10 / .NET 8, Store MSIX vs Portable"
    keywords: ["crash", "runtime", "net10", "net8", "net48", "store", "portable", "msix", "闪退", "运行库", "打不开", "报错"]
    wiki: "08-版本相关.md"
    source: ["SonicRoute/AppRuntimeIdentity.cs", "SonicRoute.Core/Compat/WindowsVersion.cs", "SonicRoute.Core/ExceptionDiagnostics.cs", "packaging/Store/Build-Package.ps1", "packaging/Store/AppxManifest.Lite.xml"]
    symbols: ["AppRuntimeIdentity.Current", "AppRuntimeIdentity.CommandEdition", "WindowsVersion.Build", "ExceptionDiagnostics.Record"]
    facts:
      - "Full and Lite editions require Windows Desktop Runtime (x64/ARM64), NOT standard console runtime."
      - "Match the runtime major version and architecture: Full and Lite use .NET 10; Legacy x64 uses .NET Framework 4.8. NET8 editions are discontinued and will not be provided in future releases."
      - "Store packaging supports Full (AppxManifest.xml) and independent Lite (Build-Package.ps1 -Edition Lite / AppxManifest.Lite.xml) reusing the matching NET10 x64 framework-dependent EXE; MSIX does not bundle .NET 10 Desktop Runtime. Do not assume Store installs that runtime automatically or infer the live Store version from the repository version."
      - "OS requirement: Windows 10 Build 19041+ (v2004) or Windows 11."
      - "Error-triggered crash diagnostics write on demand to %LocalAppData%\\SonicRoute\\Logs\\diagnostics.log (~1 MiB + .1 rotation, 32Ki char cap per entry, %TEMP% fallback) with no idle open file or timer."

  RESOURCE_AND_PERFORMANCE:
    intent: "CPU usage, memory footprint, background timers, polling frequency, v1.33 light reclaim"
    keywords: ["cpu", "memory", "resource", "poll", "leak", "lag", "virtualization", "osd", "gc", "占用", "性能", "卡顿", "内存", "后台", "虚拟化"]
    wiki: "07-技术实现.md"
    source: ["SonicRoute.Core/AudioMeterService.cs", "SonicRoute/ForegroundChangeSource.cs", "SonicRoute/App.BackgroundMonitoring.cs", "SonicRoute/App.Memory.cs", "SonicRoute/ImageDataStream.cs", "SonicRoute/OsdService.cs", "SonicRoute/DeferredPanelRow.cs", "SonicRoute.AndroidAudio/D3D11VideoSurfaceRenderer.cs"]
    symbols: ["AudioMeterService.Start", "AudioMeterService.Stop", "ForegroundChangeSource", "App.ReleaseClosedUiWindow", "App.RequestRetiredPhoneReclaim", "ImageDataStream", "OsdService.ShowVolume", "DeferredPanelRowPresenter", "D3D11VideoSurfaceRenderer"]
    facts:
      - "Event-driven first architecture using WinEventHook and CoreAudio events."
      - "Enabled process-start/exit rules use WMI events, with a 1-second snapshot fallback when enabled or events are unavailable. WMI recovery backs off from 2 to 30 seconds; no process rules means no dedicated process listener/snapshot timer."
      - "Enabled visible quick-panel meters sample active sessions and fade-out at 33ms. With no active session after fade-out, they wait for notifications; an active silent stream still samples. Conditional failure recovery is retained; close stops and disposes the meter."
      - "v1.33 Full removes explicit GC and LargeObjectHeapCompactionMode.CompactOnce on window close: App.Memory.cs runs one 1500ms idle trim (cancelled on reopen) for AppIconService, idle OSD, and AndroidAudioHost.TrimForIdle() gated by HasActiveUiWindows/active work, leaving object collection to the .NET runtime and never trimming the whole-process working set. Lite/Legacy retain one working-set trim after 1.5s with a 30s cooldown and no forced GC."
      - "ImageDataStream detaches backing MemoryStream on Dispose after BitmapImage OnLoad decode so frozen icons/covers/QR bitmaps do not retain raw PNG bytes; bad PNGs negative-cache as null after one log. D3D11VideoSurfaceRenderer releases retired HW/SW textures/SRVs immediately when switching render modes."
      - "OsdService renders first notice and target switches immediately, coalesces same-target bursts before DispatcherPriority.Render, throttles fades to 30 FPS (or <=80ms at 20 FPS on software rendering), releases idle window after 8s, and clears Application.MainWindow if rooted by first OSD."
      - "QuickPanel virtualizes rows via DeferredPanelRowPresenter when apps.Count > 20."
      - "A smaller working set or isolated benchmark does not establish a whole-app CPU, private-memory, or VRAM reduction."

  AIRPLAY_AND_PHONE_INTEGRATION:
    intent: "AirPlay receiver, H.265/HEVC video, decoder selection, combined pairing, LAN mDNS discovery, device profile restore, foreground gamepad"
    keywords: ["airplay", "apple", "hevc", "h265", "h264", "decoder", "encoder", "mdns", "qr", "pairing", "restore", "gamepad", "投屏", "配对", "解码器", "编码器", "手柄"]
    wiki: "01-使用指南.md"
    source: ["SonicRoute.AndroidAudio/AirPlay/AirPlayReceiver.cs", "SonicRoute.AndroidAudio/AirPlay/AirPlayDiscovery.cs", "SonicRoute.AndroidAudio/AirPlay/AirPlayMirrorStream.cs", "SonicRoute.AndroidAudio/AirPlay/AirPlayDecoder.cs", "SonicRoute.AndroidAudio/AirPlay/AacEldDecoder.cs", "SonicRoute.AndroidAudio/AirPlay/AirPlayAudioOutput.cs", "SonicRoute/AirPlayHost.cs", "SonicRoute/AirPlayReceiverView.xaml.cs", "SonicRoute/PhoneAudioWindow.xaml.cs", "SonicRoute/PhoneAudioWindow.AirPlay.cs", "SonicRoute/MainWindow.PhoneDevices.cs", "SonicRoute.AndroidAudio/AndroidMdnsDiscovery.cs", "SonicRoute.AndroidAudio/AndroidPhoneStore.cs", "SonicRoute.AndroidAudio/AndroidWirelessConnection.cs", "SonicRoute.AndroidAudio/AndroidStreamSettings.cs", "SonicRoute/PhoneDevicePage.xaml.cs", "SonicRoute/PhoneDevicePage.Pairing.cs", "SonicRoute/PhoneDevicePage.DirectConnection.cs", "SonicRoute/PhoneDevicePage.Streaming.cs", "SonicRoute.AndroidAudio/InProcessVirtualDisplayClient.cs", "SonicRoute.AndroidAudio/MediaFoundationH264Decoder.cs", "SonicRoute.AndroidAudio/NativeGamepadReader.cs", "android-helper/EncoderCatalog.java", "android-helper/src/org/sonicroute/android/video/VideoEncoderRunner.java"]
    symbols: ["AirPlayReceiver", "AirPlayDiscovery", "AirPlayMirrorStream", "AacEldDecoder", "AirPlayAudioOutput", "AirPlayHost", "AndroidMdnsDiscovery.DiscoverConnectionsAsync", "AndroidPhoneStore.FindWirelessConnectionCandidates", "AndroidWirelessConnection.VerifySavedConnectionsAsync", "AndroidWirelessConnection.ReconnectAsync", "PhoneAudioWindowCache.RefreshSelectedDeviceAsync", "InProcessVirtualDisplayClient.ContainsHevcRandomAccessPicture", "MediaFoundationH264Decoder.SupportsHevc", "NativeGamepadReader"]
    facts:
      - "Full v1.33 adds a self-built C# AirPlay receiver (no external runtime binaries) shared between Add Device -> AirPlay and the QuickPanel device-pane dropdown. Joins only active IPv4 multicast interfaces (224.0.0.251:5353), supports custom receiver name, optional 4-digit PIN (max 6 attempts), 2-min wait timeout, PCM/ALAC/AAC-LC (MediaFoundation) and stereo 44.1/48 kHz non-SBR AAC-ELD (C# AacEldDecoder; unsupported AAC-ELD falls back to picture-only), H.264 or optional H.265 mirror with topmost and F11/Esc fullscreen, track metadata/bounded artwork, and routing/drag-drop to PC or connected Android speaker/Bluetooth (falls back to Windows System Output on failure). Verified via simulated senders and loopback; real Apple device testing pending."
      - "Android & Windows add H.265 (HEVC): VideoEncoderRunner supports H.264 and HEVC in the same loop and falls back to H.264 within the same connection without rewriting saved settings; InProcessVirtualDisplayClient waits for an independent random-access frame (Annex B NAL 16..21) on codec config updates and skips MediaFoundation frames flagged MFSampleExtension_FrameCorruption."
      - "PhoneDevicePage.Streaming.cs adds Audio/Video Decoder selectors (default Automatic; Concentus Opus; Microsoft H.264 Video Decoder MFT D3D11/CPU; Microsoft HEVC Video Decoder MFT when supported on Windows and device) and queries EncoderCatalog (audio/video/hevc/details, CQ/HDR labels) only while the visible device settings page is active, caching up to 4 phones in memory."
      - "PhoneDevicePage.Pairing.cs & DirectConnection.cs combine auto-starting 2-min auto-refresh QR pairing (left) with non-blocking pairing code/direct connect (right), serializing cleanup on manual connect. AndroidMdnsDiscovery sends one-shot standard IN _adb-tls-connect._tcp.local queries (supporting forwarded UDP source ports and split PTR/SRV replies) on page open or Search click, while FindWirelessConnectionCandidates + VerifySavedConnectionsAsync probe up to 4 candidate addresses per saved device within a 550ms total budget (prioritizing active wireless ADB endpoints, filtering stale/expired ports) to populate the dropdown and fall back to ShowManualConnectAddress keeping the user's draft text intact on empty/failed connect. Settings Reconnect (PhoneDevicePage), Quick Phone Panel Refresh (PhoneAudioWindow), and Apps Sidebar Refresh (MainWindow.PhoneDevices, working without details open while PC app refresh stays unchanged) share PhoneAudioWindowCache.RefreshSelectedDeviceAsync -> AndroidWirelessConnection.ReconnectAsync: first checking whether existing ADB transport responds to identity queries (ConfirmLiveTransportAsync), triggering on-demand one-shot mDNS + short TCP port checks when stale (still recovering on transient device-list read errors), reconnecting and verifying identity before persisting the updated address (stale links never overwrite valid ones), ignoring stale results on selection change/removal, and cancelling when the quick phone panel hides or switches device."
      - "AndroidPhoneStore archives removed identifiable devices (RemovedProfiles/RemovedDevices, disabling clipboard while removed) for stable-identity restore on wireless reconnect/pairing, plus an explicit USB restore button; AndroidAudioSession overlaps Android output verification with old capture teardown and reuses capture across speaker/Bluetooth switches on the same phone."
      - "NativeGamepadReader restricts XInput/HID polling strictly to the current foreground non-minimized Android window (GetForegroundWindow), discarding stale queued presses on focus loss. Phone playback float-to-PCM16 conversion uses System.Numerics SIMD with scalar fallback."

  SOURCE_ARCHITECTURE_AND_BUILD:
    intent: "Codebase architecture, COM interop, multi-target compile"
    keywords: ["source", "build", "architecture", "compile", "csproj", "com interop", "架构", "编译", "源码", "工程"]
    wiki: "07-技术实现.md"
    source: ["SonicRoute.sln", "SonicRoute/SonicRoute.csproj", "SonicRoute.Core/SonicRoute.Core.csproj", "build/Version.props", "global.json"]
    symbols: ["SonicRoute", "SonicRoute.Core"]
    facts:
      - "SonicRoute WPF targets net10.0-windows. SonicRoute.Core targets net10.0-windows and net48, not net8 or netstandard2.0. Some isolated compatibility fixtures still target net8; those are not product builds."
      - "SonicRoute.Legacy uses the shared application source with a net48/x64 shell; Edition=Lite excludes Phone/AirPlay XAML and dependencies. SDK selection is maintained in global.json; development versions come only from build/Version.props."

  UPDATE_AND_RELEASE:
    intent: "Update checks, downloads, installation/rollback, runtime isolation and release workflow"
    keywords: ["update", "download", "rollback", "manifest", "protocol", "sha256", "更新", "回滚", "校验"]
    source: ["SonicRoute/Updates/UpdateService.cs", "SonicRoute/Updates/UpdateTransport.cs", "SonicRoute/Updates/UpdateProtocol.cs", "SonicRoute/Updates/UpdateInstaller.cs", "SonicRoute/Updates/UpdateBootstrap.cs", "packaging/Updates/README.md", "packaging/Store/README.md"]
    symbols: ["UpdateService.StartAsync", "UpdateService.CheckAsync", "UpdateProtocol.ValidatePackage"]
    facts:
      - "Portable auto-check is off by default. If enabled and due (at least 24h since the last attempt), startup warmup and one 15s delay precede a single async check; there is no recurring update poll. Manual checks are in Settings."
      - "Only the fixed official GitHub stable latest release is accepted; draft/prerelease and nonnumeric tags are rejected. Download and installation each require user action; there is no forced unattended update."
      - "Protocol 2 explicitly matches edition, runtime and architecture. NET10, NET8, Legacy and ARM64/x64 never silently cross channels. Store identity disables the portable updater, including worker entry points."
      - "NET8 maintenance ended. NET8 builds are discontinued and will not be provided for subsequent releases. Migration is manual through the official download page: x64 may choose NET10 or Legacy; ARM64 is directed to NET10 ARM64. Missing assets do not authorize another runtime or architecture."
      - "The original protocol-1 Lite contract means NET8 only; ambiguous dual-runtime protocol-1 metadata is refused. Old protocol-1 clients reject protocol 2. Version 1.24 has no native updater and first upgrades manually or through Store."
      - "GitHub asset digests, SHA256SUMS, manifest hashes/sizes, PE architecture, version and edition/runtime must agree. SHA-256 is integrity checking, not independent publisher authentication; portable packages/manifests are unsigned and trust official GitHub over system-validated HTTPS."
      - "The local trusted executable runs worker mode to wait, back up, replace, restart and roll back failures; downloaded scripts are never executed. Protected paths fail before exit, without silent elevation. Existing user config, rules, icons and other data are not installation targets."
      - "Interrupted or hung-process recovery may retain a journal and backups requiring a later retry/manual recovery. Startup acknowledgement is not a guarantee that every feature works; consult the updater README for recovery instructions."
      - "Release-note text belongs to the open settings view and is released through existing window cleanup, not a persistent notes cache. Verified package/installation metadata can be reused."

  CONFIG_AND_STORAGE:
    intent: "Configuration file locations, .bak backup, corrupt protection, diagnostics log, restart handoff"
    keywords: ["config", "path", "storage", "bak", "corrupt", "diagnostics", "log", "backup", "location", "配置", "路径", "备份", "日志", "目录"]
    wiki: "01-使用指南.md"
    source: ["SonicRoute.Core/AppDataRoot.cs", "SonicRoute.Core/ConfigService.cs", "SonicRoute.Core/AutoRuleStore.cs", "SonicRoute.Core/ExceptionDiagnostics.cs", "SonicRoute/RestartCoordinator.cs"]
    symbols: ["AppDataRoot.DirectoryPath", "ConfigService.ConfigPath", "ConfigService.BackupPath", "ConfigService.LoadWarning", "ExceptionDiagnostics.LogPath", "AutoRuleStore.RulesDir"]
    facts:
      - "Root dir: %LocalAppData%\\SonicRoute\\"
      - "Config: %LocalAppData%\\SonicRoute\\config.json (atomic write via temp file; streams config.json.bak before write/import/reset, normalizes 10 collections/maps on load/import, quarantines corrupt JSON to .corrupt-* and falls back to .bak, pausing saves if original cannot be preserved)"
      - "Diagnostics log: %LocalAppData%\\SonicRoute\\Logs\\diagnostics.log (written only on startup/WPF/AppDomain/unobserved task errors; ~1 MiB + .1 rotation, 32Ki chars/entry; %TEMP% fallback)"
      - "Experimental Settings consolidates Export, Import (with drop), and Clear into a single-row Config Management card; single-instance RestartCoordinator signals readiness before old instance exits."
      - "Rules dir: %LocalAppData%\\SonicRoute\\Automation\\*.json"
      - "Command dir: %LocalAppData%\\SonicRoute\\Command\\ (sr.cmd, sr-client.ps1)"
      - "Icons dir: %LocalAppData%\\SonicRoute\\Icons\\"
      - "Optional execution history: ExecutionHistory/{CommandEdition}, only when experimental mode and execution history are enabled. SONICROUTE_DATA_DIRECTORY can override the root with an absolute path for isolated tooling."

  VERSION_ARCHIVE_AND_CHANGELOG:
    intent: "Release history, changelog, v1.36, v1.35, v1.34, v1.33 and v1.32 upgrade notes"
    keywords: ["changelog", "history", "version", "update", "v1.36", "v1.35", "v1.34", "v1.33", "v1.32", "v1.31", "v1.30", "v1.25", "v1.24", "更新日志", "版本历史"]
    wiki: "09-版本历史.md"
    source: ["docs/release-v1.36.md", "docs/release-v1.35.md", "docs/release-v1.34.md", "docs/release-v1.33.md", "docs/release-v1.32.md", "docs/release-v1.31.md", "docs/release-v1.30.md"]
    symbols: ["v1.36", "v1.35", "v1.34", "v1.33", "v1.32", "v1.31", "v1.30"]
    facts:
      - "v1.36: All editions remap QuickPanel multi-output modifiers (Shift-click preserves existing selections including hidden selected outputs while adding a contiguous range; Ctrl+Shift-click selects or switches the Windows native routing endpoint including SystemDefault rebinding), differentiate DevButtonActive vs DevButtonMirror adaptive button styles, add a collapsible persisted main sidebar and narrower Apps secondary sidebar with full multi-output/optimistic parity and cross-window sync, add AudioDeviceNotificationHub and CoalescedVolumeWriter, refine idle main-window reclamation and AtomicFile backups, remove 13 audited unused symbols/resources, and preserve Store taskbar AppUserModelID on startup. Full adds AirPlay simultaneous multi-device output, Android uncompressed Raw PCM transport and 3 audio latency modes (Ultra-low, Balanced, Stable), broader Android ROM playback capture compatibility (Android 11+ requirement notice), wireless event-driven AdaptiveBitrateController with smoothed downshifts and sync-frame recovery, MediaFoundation input sample pool/ComLease/2-span decode/FPS clamping, cached ADB helper JAR with shared USB hook, and Store Full AirPlay inbound firewall rules (UDP 5353/319-320, TCP+UDP 47120-47183) with AirPlayListenerPorts."
      - "v1.35: All editions unify QuickPanel optimistic switching for PC microphone inputs (eCapture, single-select independent of playback) and single-output external/AirPlay rows without disabling buttons, update row output names optimistically across PC/Android/AirPlay (preserving default suffix on PC default rows), harden SystemDevCombo rollback/concurrency, run device-switching hotkeys via a non-blocking queue with 45ms fast-completion / 500ms minimum-pending OSD thresholds and 9-locale switching strings, and keep explicitly selected LocalAppOutputMirrors intact when native sessions move between selected endpoints. Full preserves CanChangeActiveOutputs across mode switches, instruments output startup phases without slowing virtual display input, cancels a disabled source phone's in-flight desktop clipboard write while keeping other devices active, and pre-allocates Remote/Cloud clipboard flags before EmptyClipboard."
      - "v1.34: All editions add QuickPanel Ctrl/Shift per-app multi-output playback & playback-outputs.json restore (process-tree loopback shared across local mirrors, cleared on single-output select), shared mouse hook between tray wheel & mouse hotkeys, 500ms touch hold-drag for app icons & automation reorder, and language-switch draft/delay preservation in open automation editors; Lite/Legacy defer UI/touch loading on tray-only start and Legacy embeds NAudio assemblies in EXE; Full unifies AndroidConnectionManager USB/Wi-Fi identity, dual-panel status sync & Refresh/Reconnect recovery, adds Android multi-file send & directory browse/receive (separate receive folders, cancellable), follows media route for Phone Current Output with saved custom aliases & multi-target restore, isolates phone-only playback via spare PC output before conditional source-speaker mute fallback, and fixes clipboard recovery, first-frame display from background/tray start, and AirPlay dual-surface status sync."
      - "v1.33: Full adds self-built C# AirPlay audio (PCM/ALAC/AAC-LC/stereo 44.1·48kHz non-SBR AAC-ELD) & H.264/HEVC mirror (topmost, F11/Esc fullscreen, optional 4-digit PIN, metadata/artwork, quick-panel routing/drag to PC or connected Android speaker/Bluetooth), Android H.265 with same-connection H.264 fallback/keyframe wait/corrupt-frame skip, audio/video decoder selection & visible device-page encoder cache, combined QR/code pairing card + one-shot _adb-tls-connect._tcp.local mDNS saved wireless discovery with candidate port verification (550ms budget, up to 4 addresses per saved device, active wireless ADB priority, stale port filtering, manual draft-preserving fallback), unified reconnect/refresh recovery across Settings Reconnect, Quick Phone Panel Refresh, and Apps Sidebar Refresh (identity probe first, on-demand mDNS+TCP recovery updating address only after identity verification, ignoring stale switch/remove results, cancelling on quick-panel hide/device switch), removed-device identity restore & USB explicit restore, parallel Android speaker handoff, foreground-focused non-minimized gamepad gating, and SIMD PCM16; all editions add dual independent mic OSD persistence toggles, single-row Config Management card, >20 row QuickPanel virtualization, OSD coalescing/frame caps, ImageDataStream & retired texture cleanup, Full removal of explicit shutdown GC and nonblocking LOH compaction in favor of natural runtime GC + 1500ms idle trim, config.json.bak/corrupt protection, mouse modifier arbitration, error-triggered diagnostics.log, independent Store Lite MSIX packaging, and GPL-3.0-only with offline viewer."
      - "v1.32: Full merges the pure C# Android backend (DirectAdbTransport/WinUsbAdbTransport/Spake25519/SspiPairingTls, MediaFoundation H.264/D3D11/Win32 NativeVideoWindow, and self-written Android server) removing external adb.exe, scrcpy, FFmpeg, and SDL2 binaries, adds focus-gated XInput/RawInput HID gamepad passthrough (up to 4 slots) to virtual displays, tightens the phone companion panel gap from 12 to 6 DIP, adds automatic Windows default playback device following for phone System Output, commits six C# pipeline fixes and SmartVolume curve tuning, and pools ADB/media/catalog caches with idle LOH compaction; across all editions (Full/Lite/Legacy), fixes tray long-name submenu overlap and adds bounded icon decode, 8s idle OSD release, and per-window theme dictionary loading."
      - "v1.31: Full restores aspect-preserving display0 main-display screen mirror with shared phone icon assets and GPU D3D11 rendering, adds per-device bidirectional text clipboard sync (64KiB cap, loop suppression), introduces friendly localized encoder labels with Android 29+ hardware detection and offline vendor fallback, adds 24/32/50 Mbps presets and a 120 fps limit option, uses 20ms PCM blocks and a bounded AudioTrack startup threshold, completes nine-language localization (838 keys) and fixes settings page crash on read-only binding; Lite/Legacy remain PC-only without phone modules."
      - "v1.30: Full adds optional Android phone audio routing, explicit phone speaker/Bluetooth output control, quick-panel phone peak meters, default-on SmartVolume and per-app virtual displays; desktop adds compact/full quick-panel app row layout options, 39 automation actions (current-app mic mute), config import preview and coalesced volume writes; Lite/Legacy exclude phone modules and NET8 builds are discontinued."
      - "v1.29: Expandable output endpoint volume panel, independent retained-device filter, deferred loading and event-driven incremental refresh; Shift wheel controls system volume. JSON/language and audio-meter work was reduced without a whole-app CPU claim."
      - "v1.28: Inline application renaming, shared routing card, independent mute/activity and hidden-panel markers; Alt wheel changes app output, Alt+Shift wheel changes system output. Existing device hotkeys remain."
      - "v1.27: One quick panel, session notification lifecycle, reliable mute hotkey targets, custom device titles, shared scrollbars and reusable settings rows. v1.26: Protected-app icon fallback and runtime-specific persistence."
      - "v1.25: .NET 10 default, native updater, 37 actions, drag icon, 850px panel."
      - "v1.24: Automation starter templates, optional recent execution details and per-app custom icons; later protected-app icon fixes are documented in v1.26."

DOMAIN_ENUM_REGISTRY:
  AutoRuleTrigger:
    0: { name: Hotkey, scope: GLOBAL_INPUT, desc: "Key combination or mouse button" }
    1: { name: AppStart, scope: PROCESS_EVENT, desc: "Process creation detected via Trace/Snapshot" }
    2: { name: AppSwitch, scope: FOREGROUND_EVENT, desc: "Foreground process changes and matches the configured application" }
    3: { name: AppExit, scope: PROCESS_EVENT, desc: "Process termination detected" }
    4: { name: Schedule, scope: TIME_EVENT, desc: "Single/Daily/Weekly schedule" }
    5: { name: Startup, scope: LIFECYCLE_EVENT, desc: "SonicRoute app boot completion (once per run)" }

  AutoRuleAction:
    0: { name: SetSystemOutput, target: DEFAULT_RENDER_DEVICE, param: DeviceID }
    1: { name: SetSystemInput, target: DEFAULT_CAPTURE_DEVICE, param: DeviceID }
    2: { name: SetSystemVolume, target: SYSTEM_MASTER_VOLUME, param: 0..100 }
    3: { name: ToggleSystemMute, target: SYSTEM_MASTER_VOLUME, param: TOGGLE }
    4: { name: SetAppVolume, target: APP_PLAYBACK_SESSION, param: 0..100 }
    5: { name: ToggleAppMute, target: APP_PLAYBACK_SESSION, param: TOGGLE }
    6: { name: SetAppOutput, target: APP_PLAYBACK_ROUTING, param: DeviceID }
    7: { name: SetAppInput, target: APP_CAPTURE_ROUTING, param: DeviceID }
    8: { name: LaunchProgram, target: OS_EXEC, param: "LaunchItems (Path, OpenWith), LaunchMode" }
    9: { name: RunPowerShell, target: OS_EXEC, param: "ProgramPaths (script path or command)" }
    10: { name: ShowOsd, target: UI_HUD, param: "OsdTitle, OsdText" }
    11: { name: SetSystemMute, target: SYSTEM_MASTER_VOLUME, param: BOOL_EXPLICIT }
    12: { name: SetAppMute, target: APP_PLAYBACK_SESSION, param: BOOL_EXPLICIT }
    13: { name: AdjustSystemVolume, target: SYSTEM_MASTER_VOLUME, param: "DeltaPercent (+/-)" }
    14: { name: AdjustAppVolume, target: APP_PLAYBACK_SESSION, param: "DeltaPercent (+/-)" }
    15: { name: SetGlobalMicMute, target: ALL_CAPTURE_ENDPOINTS, param: BOOL_EXPLICIT }
    16: { name: ToggleGlobalMicMute, target: ALL_CAPTURE_ENDPOINTS, param: TOGGLE }
    17: { name: ExecuteRule, target: AUTOMATION_ENGINE, param: "RuleID (Chained Execution)" }
    18: { name: SetMicrophoneMute, target: SPECIFIC_CAPTURE_ENDPOINT, param: "DeviceID, BOOL_EXPLICIT" }
    19: { name: ToggleMicrophoneMute, target: SPECIFIC_CAPTURE_ENDPOINT, param: "DeviceID, TOGGLE" }
    20: { name: SetPlaybackDeviceVolume, target: SPECIFIC_RENDER_ENDPOINT, param: "DeviceID, 0..100" }
    21: { name: AdjustPlaybackDeviceVolume, target: SPECIFIC_RENDER_ENDPOINT, param: "DeviceID, DeltaPercent" }
    22: { name: SetPlaybackDeviceMute, target: SPECIFIC_RENDER_ENDPOINT, param: "DeviceID, BOOL_EXPLICIT" }
    23: { name: TogglePlaybackDeviceMute, target: SPECIFIC_RENDER_ENDPOINT, param: "DeviceID, TOGGLE" }
    24: { name: SetDefaultInputVolume, target: RUNTIME_DEFAULT_CAPTURE, param: 0..100 }
    25: { name: AdjustDefaultInputVolume, target: RUNTIME_DEFAULT_CAPTURE, param: DeltaPercent }
    26: { name: SetDefaultInputMute, target: RUNTIME_DEFAULT_CAPTURE, param: BOOL_EXPLICIT }
    27: { name: ToggleDefaultInputMute, target: RUNTIME_DEFAULT_CAPTURE, param: TOGGLE }
    28: { name: SetAppInputMute, target: APP_CAPTURE_SESSION, param: "ProcessName, BOOL_EXPLICIT" }
    29: { name: ToggleAppInputMute, target: APP_CAPTURE_SESSION, param: "ProcessName, TOGGLE" }
    30: { name: SetAllAppsVolume, target: ALL_ACTIVE_PLAYBACK_SESSIONS, param: 0..100 }
    31: { name: AdjustAllAppsVolume, target: ALL_ACTIVE_PLAYBACK_SESSIONS, param: DeltaPercent }
    32: { name: SetAllAppsMute, target: ALL_ACTIVE_PLAYBACK_SESSIONS, param: BOOL_EXPLICIT }
    33: { name: ToggleAllAppsMute, target: ALL_ACTIVE_PLAYBACK_SESSIONS, param: TOGGLE }
    34: { name: ResetAllAppRouting, target: ALL_PERSISTED_APP_ROUTES, param: RESET_TO_DEFAULT }
    35: { name: ShowQuickPanel, target: UI_WINDOW, param: IDEMPOTENT_SHOW }
    36: { name: HideQuickPanel, target: UI_WINDOW, param: IDEMPOTENT_HIDE }
    37: { name: SetCurrentAppInputMute, target: RUNTIME_CURRENT_APP_CAPTURE_SESSION, param: BOOL_EXPLICIT }
    38: { name: ToggleCurrentAppInputMute, target: RUNTIME_CURRENT_APP_CAPTURE_SESSION, param: TOGGLE }

DATA_PATHS_&_CONFIG_SCHEMA:
  root_dir: "%LocalAppData%\\SonicRoute\\"
  config_file: "%LocalAppData%\\SonicRoute\\config.json"
  config_backup: "%LocalAppData%\\SonicRoute\\config.json.bak"
  diagnostics_log: "%LocalAppData%\\SonicRoute\\Logs\\diagnostics.log"
  rules_dir: "%LocalAppData%\\SonicRoute\\Automation\\*.json"
  command_dir: "%LocalAppData%\\SonicRoute\\Command\\ (sr.cmd, sr-client.ps1)"
  icons_dir: "%LocalAppData%\\SonicRoute\\Icons\\"
  history_dir: "%LocalAppData%\\SonicRoute\\ExecutionHistory\\{CommandEdition}\\ (optional)"
  updates_dir: "%LocalAppData%\\SonicRoute\\Updates\\"
  root_override: "SONICROUTE_DATA_DIRECTORY (absolute path; otherwise the default root above)"
  pipe_pattern: "\\\\.\\pipe\\SonicRoute.RuleCommand.{CommandEdition}.{SessionId}.{UserSid}"

QUERY_DECISION_MATRIX_FOR_AGENTS:
  WHEN user_says_routing_fails:
    CHECK_1: "Identify target, selected device, app privilege level and HRESULT; distinguish missing icon/process metadata from an actual route-write failure."
    CHECK_2: "For protected games record the title/audio mode and test independently; pre-launch routing is only a possible workaround, not a confirmed universal fix."
    CHECK_3: "Establish a WASAPI session by starting the app and playing audio; inactive, expired and absent sessions are different states."
  WHEN user_asks_cli_or_scripting:
    SYNTAX: "sr <RuleName|RuleID> OR sr.cmd <RuleName|RuleID>"
    IPC_PROTOCOL: "Named pipe SonicRoute.RuleCommand.{Edition}.{SessionId}.{UserSid} (same session/user). Connect timeout 250ms (sr) / 5000ms (--run-rule); write timeout 10s; no fixed execution timeout."
    EXIT_CODE_MAP: "0=ok, 1=step_failed, 2=invalid_arguments, 3=rule_not_found, 4=ambiguous_rule, 5=rule_busy, 6=server_unavailable, 7=canceled, 8=internal_error."
  WHEN user_asks_runtime_error:
    ERROR_MISSING_NET_DESKTOP:
      CAUSE: "Installed base .NET Runtime instead of Windows Desktop Runtime."
      FIX: "Download .NET Desktop Runtime (x64/ARM64) from official Microsoft link."
    ALTERNATIVE: "On x64, Legacy uses .NET Framework 4.8 instead of .NET Desktop Runtime. ARM64 users should use matching ARM64 Lite/runtime; do not recommend a nonexistent Legacy ARM64 build."
  WHEN user_asks_airplay_or_hevc:
    AIRPLAY_CHECK: "Confirm Full edition, active IPv4 multicast LAN interface, and same subnet. Unsupported AAC-ELD configs fall back to picture-only. Real Apple device testing remains pending."
    HEVC_CHECK: "Confirm Windows HEVC MFT decoder availability and Android encoder capability. Encoder startup failure falls back to H.264 on the same connection; keyframe recovery waits for an independent frame."
  WHEN user_asks_corrupt_config_or_crash:
    DIAGNOSTICS: "Corrupt config.json is moved to .corrupt-* and falls back to config.json.bak (auto-overwrite pauses if original cannot be preserved). Error-triggered crash logs are in Logs/diagnostics.log."
  WHEN user_asks_cpu_consumption:
    RESPONSE_FACT: "System events drive detection, with necessary 1-second process fallback and conditional failure recovery. Active visible meters still sample at 33ms; inactive sessions wait for notifications. Full v1.33 removes explicit shutdown GC and nonblocking LOH compaction in favor of natural runtime GC and 1500ms idle trim. No whole-app CPU or memory reduction is claimed from isolated microbenchmarks."

<div align="right"><sub><a href="https://github.com/kunkunkunQoQ/SonicRoute/wiki/AI" title="AI Context">🤖 Wiki AI Knowledge Base</a></sub></div>
