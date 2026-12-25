<!-- SONICROUTE_MACHINE_KNOWLEDGE_SPEC -->
# SonicRoute · AI 索引

本页为常青检索摘要，供回答使用、排障和架构问题时快速定位。**实时版本号、附件哈希与源码级符号索引**以 [GitHub Releases Latest](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest)、仓库 [`build/Version.props`](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/build/Version.props) 与自动生成的 [README.ai.md](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/README.ai.md) 为准。[版本选型](08-版本相关#version-channels) · [历史记录](09-版本历史) · [开发节奏公告（#14）](08-版本相关#dev-notice)

## 平台、版型和依赖

```yaml
SCHEMA_SPEC:
  system: SonicRoute
  version_source: "https://api.github.com/repos/kunkunkunQoQ/SonicRoute/releases/latest (source: build/Version.props)"
  license: GPL-3.0-only
  windows_min_build: 19041
  process_loopback_attempt_min_build: 19041
  process_loopback_note: "Attempt VAD\\Process_Loopback from build 19041; confirm availability from activation and observed PCM packets (with explicit 32-bit IEEE float stereo fallback when PCM16 is rejected)."
  windows_repository: https://github.com/kunkunkunQoQ/SonicRoute
  discussions: https://github.com/kunkunkunQoQ/SonicRoute/discussions
  android_repository: https://github.com/kunkunkunQoQ/SonicRoute-App
  portable_downloads: https://github.com/kunkunkunQoQ/SonicRoute/releases
  stable_metadata: https://api.github.com/repos/kunkunkunQoQ/SonicRoute/releases/latest
  wpf_reference_tag: v1.36
  maintenance_notice_2026_12_06:
    issue: https://github.com/kunkunkunQoQ/SonicRoute/issues/14
    summary: "Updates temporarily slowed due to studies/exams; expected to resume around mid-January 2027; project remains maintained."
RELEASE_EDITIONS:
  Full:
    architectures: [x64, arm64]
    deployment: native_aot_self_contained_exe
    runtime: ".NET 10 included"
    ui: Win32 / Direct2D / DirectWrite
    features: [pc_audio, routing_canvas, native_plugins_api1, audio_groups, volume_links, multi_output_sync_window, experimental_endpoint_loopback, automation_9x42, execution_history, theme_background_crop, window_placement, v2_srconfig_transfer, windows_link, windows_link_drive_share, windows_link_relay, bluetooth_a2dp_receiver, whole_pc_audio_to_phone, android_app_pairing, adb, airplay_receiver]
  Lite:
    architectures: [x64, arm64]
    deployment: native_aot_self_contained_exe
    runtime: ".NET 10 included"
    ui: Win32 / Direct2D / DirectWrite
    features: [pc_audio, routing_canvas, native_plugins_api1, audio_groups, volume_links, multi_output_sync_window, experimental_endpoint_loopback, automation_9x42, execution_history, theme_background_crop, window_placement, v2_srconfig_transfer]
  arm64_hardware_status: experimental
  portable_update_selection: [edition, runtime, architecture]
  store_update_provider: Microsoft Store
```

桌面系统要求为 Windows 10 2004（内部版本 19041）或更高版本、Windows 11。普通应用路由和特定进程树的音频捕获有各自的系统门槛。旧 WPF Full/Lite 1.36 需要额外的 .NET 10 Desktop Runtime。Windows Link（PC 间局域网音频共享与文件互传）与蓝牙 A2DP 接收自 2.02 起内置于 Full，2.10 为 Windows Link 增加可选自建外网中继；音频分组、音量联动、多输出同步窗口与执行记录在 Full 与 Lite 中提供。[版型与历史运行要求](08-版本相关) · [微软进程回环示例](https://learn.microsoft.com/en-us/samples/microsoft/windows-classic-samples/applicationloopbackaudio-sample/)

## 按问题跳转

| 涉及的问题 | 先区分什么 | 读者入口 · 源码 |
| --- | --- | --- |
| 选了耳机、游戏仍从音箱出声 | 系统默认、单应用原生输出、附加捕获转发是三个不同状态。用有音频会话的应用验证，记录所选端点和 Windows Build | [路由说明](02-功能特性) · [原生策略](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Audio/Policy.cs) |
| 画布连线、设备改名、音量或静音 | 实线对应本机主路由，虚线对应附加转发，绿色线对应录音。应用滑块、转发滑块和设备滑块分别写入各自的对象 | [画布与转发](01-使用指南#multi-output) · [画布交互](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Product/Views/AppsPageView.Canvas.cs) |
| 应用重启或耳机重新连接 | Windows 持久化原生端点，SonicRoute 保存和恢复多输出组合。本机关掉 SonicRoute 后，附加转发停止 | [多输出恢复](07-技术实现#v134-多输出播放与恢复) · [恢复逻辑](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Product/Routing/AppPlaybackRestore.cs) |
| 把多个应用归为一组或联动多路输出的音量 | 分组是画布上的逻辑控制层；音量联动只作用于输出音量面板中带联动标记的输出，不等于快速面板的多选附加输出；同步窗口只对齐阈值内的本地输出，默认为 45 ms、0 关闭同步 | [音频分组](01-使用指南#audio-groups) · [音量联动](02-功能特性#volume-link) · [实现](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Product/Audio/ProductAudio.Links.cs) |
| 快捷键或托盘作用于另一应用 | 核对「默认控制的应用」、应用是否允许自动切换，以及设备顶部与应用行的作用范围 | [快捷键](03-快捷键) · [目标选择顺序](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/SonicRoute.Core/CurrentAppSelection.cs) |
| Android 连接、文件或画面 | 核对 Windows 是否为 Full，再确认当前连接选的是 App 还是 ADB。App 八位核对码、ADB 六位配对码、ADB 已配对设备的连接端口用途不同；已采用 BoringSSL/小米仅组播 ADB 配对回复修复；Android 1.3+/1.4+ 支持动态增删最多 32 个采集应用、热点（UDP 41077）、共享横幅/复用时长、可选整屏操控（`display.input`）与前台纯文本剪贴板 | [Android 互联](10-设备互联) · [Windows 设备集成](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/docs/sonicroute-windows-android.md) |
| AirPlay 与蓝牙接收 | 检查 Full、接收开关、Win10 2004+ A2DP 支持、可用 IPv4 局域网与目标输出选择 | [设备互联](10-设备互联) · [蓝牙接收](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Product/Bluetooth/BluetoothReceiver.cs) · [AirPlay](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/SonicRoute.AndroidAudio/AirPlay/AirPlayReceiver.cs) |
| Windows Link 局域网电脑互联 | 核对两端均运行 Full、UDP 41075 与 TCP 41076–41091 连通性及 8 位配对码；支持本地盘符共享与可选自建外网中继（`tools/windows-link-relay/relay.py`，默认 TCP 41443，仅转发内层 TLS，首配仍在同一局域网），注意不含窗口/屏幕共享 | [Windows Link](10-设备互联#windows-link) · [WindowsLink 源码](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Product/WindowsLink/WindowsLink.cs) |
| 自动化没有执行 | 区分触发方式、规则是否启用、手动执行与步骤错误；分组目标规则需使用现有分组，执行记录默认关闭且需在实验设置开启（1–64 MB 上限，默认 4 MB）。应用启动和退出依赖进程事件（`ProcessTraceNames` 核对时间戳防截断误判） | [规则与配方](04-自动化规则) · [宿主自动化](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Product/Automation/ProductAutomation.cs) |
| 命令行、Stream Deck 或 AutoHotkey | `sr` 查找当前用户会话里的运行实例。`SonicRoute.exe --run-rule` 在无实例时可创建临时宿主。诊断命令 `--control` 仅供隔离实例使用 | [命令行和退出码](05-命令行执行规则) · [程序入口](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Product/Program.cs) |
| 配置迁移、背景图、CPU 或内存 | `.srconfig` v2 通过 `--restore-configuration` 事务化恢复并保留本机配对/自启边界；`UiFrameClock` 按需重绘动画 | [配置备份](01-使用指南#7-配置备份) · [架构、存储与构建](07-技术实现) |
| 插件导入、热重载或插件导致无法启动 | 四种运行时（`declarative`/`process`/`native_dsp`/`hybrid`），按版型隔离在 `Plugins\<Full|Lite>\`；异常时退出实例后用 `SonicRoute.exe --safe-mode --main` 恢复（已有实例运行则退出码 `6`） | [插件系统](11-插件系统) · [插件协议](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/docs/PLUGIN_PROTOCOL.md) |

## Full 设备能力

```yaml
ANDROID_APP:
  version_source: "https://api.github.com/repos/kunkunkunQoQ/SonicRoute-App/releases/latest"
  optional_for_pc: true
  standalone_on_phone: "Switches per-app playback outputs (speaker, Bluetooth, wired/USB) or plays to a second output on Android 10+; third-party apps require Shizuku or direct Root"
  pairing: same_LAN_or_hotspot_UDP_41077_and_eight_digit_comparison
  platform: "Android 10+"
  transport: SRAP
  audio: [pc_to_phone, whole_pc_to_phone, permitted_phone_audio_to_pc]
  dynamic_multi_app_capture: "1-32 same-user apps live add/remove; requires Android 1.3+ with compatible Windows 2.10+"
  projection_grant: "reused within one PC connection for screen/audio; Android 14+ default-display config skips range picker; v1.4 adds configurable keep-alive (session/15m/1m) and heads-up sharing alerts"
  boot_start: opt-in
  app_unlink: unlink App while keeping standalone paired device
  display: "Android system consent mirror; v1.4 adds opt-in whole-screen remote control (display.input / input_v1, privileged or zero-background-listener accessibility engine); display.virtual remains unsupported without ADB"
  mirror_clipboard_v14: "opt-in manual foreground plain-text only (<=4096 UTF-8 bytes, unlocked+focused); background clipboard & files still require ADB"
  reconnect: trusted_peer_and_phone_receiver_enabled
ADB:
  authorization: authorized_USB_or_Android_11_plus_wireless_debugging
  companion_apk_required: false
  wireless_pairing: QR_or_six_digit_code
  features: [per_app_audio, independent_app_display, main_screen_mirror, input, shared_storage_files, text_clipboard]
  android_playback_capture: "Android 11+ and vendor/app capture policy"
  clipboard_limit_utf8_bytes: 65536
  video: "H.264 or HEVC when both the phone encoder and Windows decoder support it"
PROFILE_LINKING:
  requirement: active_verified_ADB_and_paired_App_on_the_same_phone
  action: confirm_identity_then_select_channel_mode_or_cooperative_audio
  channel_modes: [AutomaticChannels, AdbOnly, AppOnly]
AIRPLAY:
  role: receiver
  needs: [Full, LAN, enabled_receiver]
  output: [audio_session, screen_mirror]
WINDOWS_LINK:
  role: [source, receiver]
  needs: [Full, same_LAN_pairing, UDP_41075_discovery_or_manual_endpoint, TLS13_P256_eight_digit_pairing, TCP_41076_41091]
  optional_relay: "self-hosted WLR1 relay (tools/windows-link-relay/relay.py, default TCP 41443); forwards inner TLS; LAN direct preferred"
  features: [app_audio_sharing, whole_pc_audio_sharing, local_or_dual_or_android_playback, bidirectional_file_folder_transfer]
  window_or_screen_sharing: false
BLUETOOTH_RECEPTION:
  role: receiver
  needs: [Full, windows_10_2004_build_19041_plus, WinRT_AudioPlaybackConnection, paired_bluetooth_source]
  features: [a2dp_sink_capture_hiding, speaker_or_android_routing, endpoint_recovery]
```

手机 App 配对、投屏授权、ADB 调试授权和手机本机的高级音频路由是不同操作。ADB 互联无需安装手机端 App；SonicRoute 安卓版除用于免调试配对外，也可不连电脑在手机上独立设置各个应用的播放输出设备（切换第三方应用需 Shizuku 或 Root）。Android 1.4 在 1.3 的动态多应用采集与授权复用基础上，新增本机热点发现、共享横幅与复用时长、可选整屏远程操控（`display.input` / `input_v1`，独立应用虚拟屏 `display.virtual` 仍需已授权 ADB）、自适应视频与可选前台纯文本剪贴板。Android 播放捕获取决于系统和来源应用的策略。[设备操作手册](10-设备互联) · [Android 权限](https://github.com/kunkunkunQoQ/SonicRoute-App/blob/main/docs/permissions.md)

## 本地存储与命令

```yaml
DATA_PATHS:
  portable_root: '%LOCALAPPDATA%\SonicRoute'
  main_settings: config.json
  previous_settings: config.json.bak
  saved_output_sets: playback-outputs.json
  automation_rules: 'Automation\*.json'
  short_command: 'Command\sr.cmd'
  icons: Icons
  optional_rule_history: 'ExecutionHistory\{CommandEdition} (off by default; 1-64 MB limit, default 4 MB)'
  diagnostics: 'Logs\diagnostics.log'
  phone_profiles_full: android-phone.json
  phone_stream_settings_full: android-audio.json
  phone_clipboard_full: phone-clipboard.json
  windows_link_full: 'windows-link.json (includes optional Internet relay endpoint, key, and certificate fingerprint; protect)'
  portable_config_archive: "v2 .srconfig (--restore-configuration transactional rollback; excludes local trust, autostart, update timestamp, receiver PIN/switches)"
CLI_AND_SHORT_COMMAND_SPEC:
  selectors: [rule_name, rule_id]
  running_instance: 'sr "selector"'
  specific_portable_edition: [--full, --lite]
  executable: 'SonicRoute.exe --run-rule "selector"'
  pipe: '\\.\pipe\SonicRoute.RuleCommand.{CommandEdition}.{SessionId}.{UserSid}'
  exit_codes:
    0: ok
    1: step_failed
    2: invalid_arguments
    3: rule_not_found
    4: ambiguous_rule
    5: rule_busy
    6: server_unavailable
    7: canceled
    8: internal_error
```

Full 和 Lite 的普通便携版沿用现有用户目录。商店由 Windows 按包身份管理数据和更新，显式隔离配置的测试实例使用各自的目录。[数据根目录](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Product/Protocol/CandidateEnvironment.cs) · [配置读写](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/SonicRoute.Core/ConfigService.cs) · [命令客户端](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/Native/Product/Protocol/RuleCommand.ps1)

<details>
<summary>自动化触发与动作编号（2.20+：9 个触发器，42 个动作；v2.11 为 8 个触发器 / 41 个动作；最新源码以 AutoRule.cs 为准）</summary>

```yaml
DOMAIN_ENUM_REGISTRY:
  AutoRuleTrigger:
    0: { name: Hotkey, scope: GLOBAL_INPUT, desc: "Key combination or mouse button" }
    1: { name: AppStart, scope: PROCESS_EVENT, desc: "Process creation detected via Trace/Snapshot" }
    2: { name: AppSwitch, scope: FOREGROUND_EVENT, desc: "Foreground process changes and matches the configured application" }
    3: { name: AppExit, scope: PROCESS_EVENT, desc: "Process termination detected" }
    4: { name: Schedule, scope: TIME_EVENT, desc: "Single/Daily/Weekly schedule" }
    5: { name: Startup, scope: LIFECYCLE_EVENT, desc: "SonicRoute app boot completion (once per run)" }
    6: { name: ExternalAudioConnected, scope: EXTERNAL_AUDIO, desc: "Matching external audio source connects (Full only)" }
    7: { name: ExternalAudioDisconnected, scope: EXTERNAL_AUDIO, desc: "Matching external audio source disconnects (Full only)" }
    8: { name: Plugin, scope: PLUGIN_EVENT, desc: "Event emitted by an enabled plugin (2.20+)" }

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
    41: { name: CycleGroupOutput, target: AUDIO_GROUP_ROUTING, param: "Group target; cycles the next visible playback device" }
    42: { name: CycleGroupInput, target: AUDIO_GROUP_CAPTURE_ROUTING, param: "Group target; cycles the next visible capture device" }
    43: { name: Plugin, target: PLUGIN_ACTION, param: "PluginID, ActionID (2.20+)" }
```

</details>

操作 4 / 5 / 6 / 7 / 12 / 14 也可将音频分组作为目标；编号 39、40 已停用。

[规则及枚举定义](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/SonicRoute.Core/Models/AutoRule.cs) · [桌面完整源码索引](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/README.ai.md) · [1.36 Wiki AI 归档](https://github.com/kunkunkunQoQ/SonicRoute/wiki/AI/1b51ffca5955884b3ba65a108a00fdf8d0603d26)
