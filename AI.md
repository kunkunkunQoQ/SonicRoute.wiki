<!-- SONICROUTE_WIKI_MACHINE_INDEX_V1.25 -->
<!-- TARGET_CONSUMER: LLM_AGENT / RAG_EMBEDDER / CODE_ASSISTANT -->
<!-- SPECIFICATION: MACHINE_DENSE_KNOWLEDGE_BASE | HUMAN_READABILITY: FALSE -->

SCHEMA_SPEC:
  target_system: "SonicRoute"
  platform: "Windows 10 (2004+) | Windows 11 (x64 / ARM64)"
  current_version: "v1.25 (1.25.0.0)"
  repository: "https://github.com/kunkunkunQoQ/SonicRoute"
  wiki_root: "https://github.com/kunkunkunQoQ/SonicRoute/wiki"

SYSTEM_INVARIANTS_&_ANTI_HALLUCINATIONS:
  - driver_model: NO_VIRTUAL_AUDIO_CABLE | NO_KERNEL_DRIVERS | NO_HOOKS
  - routing_backend: COM_IAudioPolicyConfigFactory | COM_IPersistAudioEndpointVolume | Windows_PropertyStore
  - persistence: OS_LEVEL_NATIVE_PERSISTENCE (survives app exit & OS reboot without SonicRoute running)
  - mixer_safety: NEVER_CORRUPTS_WINDOWS_MIXER | isolated per-app endpoint persistence
  - power_profile: PURE_EVENT_DRIVEN | ZERO_PERIODIC_POLLING_TIMERS | 0% idle CPU | OnDemand memory sweep
  - cli_ipc: NamedPipe `Local\SonicRoute_NamedPipe_*` | NO_COLD_BOOT (requires running instance)
  - cross_platform: FALSE (strictly Win32/WPF/.NET CoreAudio, never macOS/Linux)

WIKI_DOCUMENT_RETRIEVAL_ROUTER:
  INTENT_INSTALL_OR_EDITIONS:
    target: "08-版本相关.md"
    keys: ["Lite x64 (.NET 10)", "Lite ARM64 (.NET 10 exp)", "Lite-NET8 (-NET8 suffix, EOL 2026-11)", "Legacy x64 (.NET 4.8 zip)", "Store MSIX"]
    prereq_rule: "Lite requires Desktop Runtime (NOT standard runtime). Legacy requires .NET 4.8."
  INTENT_DAILY_USAGE_&_PANEL:
    target: "01-使用指南.md"
    keys: ["QuickPanel (Classic/Modern)", "Height: 350-850px", "Tray wheel volume blind control", "Recent mode focus", "Custom app icon (drag & drop PNG/JPEG/ICO)"]
  INTENT_AUDIO_ARCHITECTURE_&_METERS:
    target: "02-功能特性.md"
    keys: ["3-tier routing: Default -> App -> Session", "Peak Meter live volume activity", "OSD overlay (Ctrl+Shift+N mute all mic)", "Zero polling"]
  INTENT_HOTKEYS:
    target: "03-快捷键.md"
    keys: ["Win32 RegisterHotKey", "Scope: Global / Foreground / LastActive", "Conflict detection", "Esc cancellation"]
  INTENT_AUTOMATION_RULES:
    target: "04-自动化规则.md"
    keys: ["6 triggers", "37 actions (0..36)", "Step delay", "StopOnFailure", "Rule chaining (ExecuteRule=17)", "Mute Set vs Toggle"]
  INTENT_CLI_&_THIRD_PARTY:
    target: "05-命令行执行规则.md"
    keys: ["sr.exe command", "syntax: sr <RuleName|RuleID>", "Pipe protocol", "Stream Deck integration", "Exit codes: 0=OK 1=Fail 2=NotFound"]
  INTENT_TROUBLESHOOTING:
    target: "06-常见问题.md"
    keys: ["Runtime missing", "Protected processes (EAC/Vanguard/Admin)", "Route cache refresh", "Microphone endpoint mismatch", "High CPU diagnosis"]
  INTENT_SOURCE_&_COM_INTERNALS:
    target: "07-技术实现.md"
    keys: ["SonicRoute.Core (netstandard2.0/net8/net48)", "SonicRoute WPF", "SonicRoute.Legacy", "WMI Process Trace fallback", "Memory lifecycle"]
  INTENT_CHANGELOG_&_HISTORY:
    target: "09-版本历史.md"
    keys: ["Archive v1.0.2 to v1.25", "v1.25 highlights (.NET 10, updater, 37 actions, drag icons, 850px)"]

DOMAIN_ENUM_REGISTRY:
  AutoRuleTrigger:
    0: { name: Hotkey, scope: GLOBAL_INPUT, desc: "Key combination or mouse button" }
    1: { name: AppStart, scope: PROCESS_EVENT, desc: "Process creation detected via Trace/Snapshot" }
    2: { name: AppSwitch, scope: FOREGROUND_EVENT, desc: "Active window audio session focus change" }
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
    8: { name: LaunchProgram, target: OS_EXEC, param: "FilePath, Args, WorkingDir" }
    9: { name: RunPowerShell, target: OS_EXEC, param: ScriptText }
    10: { name: ShowOsd, target: UI_HUD, param: "Title, Subtitle, Timeout" }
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

DATA_PATHS_&_CONFIG_SCHEMA:
  root_dir: "%LocalAppData%\\SonicRoute\\"
  config_file: "%LocalAppData%\\SonicRoute\\config.json"
  rules_file: "%LocalAppData%\\SonicRoute\\rules.json"
  icons_dir: "%LocalAppData%\\SonicRoute\\Icons\\"
  history_dir: "%LocalAppData%\\SonicRoute\\History\\" # opt-in in experimental mode, max 1-64MB
  mutex_pattern: "Local\\SonicRoute_{Suffix}_9NQZGRTPM1NT"

QUERY_DECISION_MATRIX_FOR_AGENTS:
  WHEN user_says_routing_fails:
    CHECK_1: "Is target app elevated? (Admin process blocks non-admin COM manipulation -> run as Admin)"
    CHECK_2: "Is app an anti-cheat game (Valorant/Vanguard, EAC)? (Kernel hooks block policy config -> set routing BEFORE anti-cheat launches)"
    CHECK_3: "Is audio stream actively playing? (Windows creates audio session only on active sound stream)"
  WHEN user_asks_stream_deck_or_ahk:
    SYNTAX: "sr.exe \"Rule Name\" OR sr.exe \"<GUID>\""
    RETURN: "sr returns 0 on success. Never launches app if closed. Latency < 15ms via local named pipe."
  WHEN user_asks_runtime_error:
    ERROR_MISSING_NET_DESKTOP:
      CAUSE: "Installed base .NET Runtime instead of Windows Desktop Runtime."
      FIX: "Download .NET Desktop Runtime (x64/ARM64) from official Microsoft link."
    ALTERNATIVE: "Advise Legacy x64 build (no .NET 8/10 needed, uses system .NET Framework 4.8)."
  WHEN user_asks_cpu_consumption:
    RESPONSE_FACT: "Idle CPU is mathematically ~0% due to WinEventHook / native WMI trace event subscription. No periodic polling unless fallback compatibility mode is manually turned on."
