# How To Use Web Socket

HarmonyOS smart watch codelab for the Network Kit WebSocket client. The single page shows one status text; tapping it connects to the public echo server `wss://ws.postman-echo.com/raw`, sends "Hello from HarmonyOS!" on open, shows the echoed message and closes the connection when the echo arrives. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page; state in an `@ObservedV2` singleton |
| SDK | HarmonyOS 5.1.0(18), compatible only (`build-profile.json5` has no `targetSdkVersion`) |
| Kits | Network Kit (`webSocket`), Basic Services Kit, Ability Kit, Performance Analysis Kit, Core File Kit (template backup ability) |
| Permissions | `ohos.permission.INTERNET` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Status text bound to `webSocketManager.text`; tap calls `setupWebSocket()` |
| `entry/src/main/ets/services/WebSocketService.ets` | `WebSocketManager`: `open`, `message`, `close`, `error` handlers, `connect`, `send`, `close`; exported as `webSocketManager` |

## Before it runs

- The watch needs internet access, and the demo depends on `ws.postman-echo.com` being up. Change `defaultIpAddress` in `WebSocketService.ets` to use another echo server.
- `connectLiveSocket()` has an empty `apiUrl` placeholder; set a server URL before using it.
- `isConnected` is never set to `true`, so `connectLiveSocket`, `disconnectLiveSocket` and `sendMessage` currently return early or do nothing useful. Only `setupWebSocket()` is wired to the UI.
- The manager creates one socket for its whole lifetime and registers handlers on every tap; a closed WebSocket cannot be reconnected, so create a new socket per session if you extend the flow.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator with network access; watch `hilog`/console output for the connection events. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
