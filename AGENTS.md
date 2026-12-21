# Smart Scale – HarmonyOS Wearable App

HarmonyOS smart watch app that connects to a Mi Scale 2 over BLE, shows the live weight on a ring, saves stable readings to a local database, lists them with swipe to delete and draws the last 10 as a line chart. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | Connectivity Kit (`ble` GATT client), ArkData (`relationalStore`), Ability Kit, Basic Services Kit, ArkUI, Performance Analysis Kit |
| OHPM packages | `@mcui/mccharts` `^2.8.9` (root `oh-package.json5`) |
| Permissions | `ohos.permission.ACCESS_BLUETOOTH` |
| Tests | Only the DevEco template tests exist (`src/test`, `src/ohosTest`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Main.ets` | Start page: scan, GATT connection, weight parsing, live view |
| `entry/src/main/ets/pages/Records.ets` | History; the chart button appears with more than 5 records |
| `entry/src/main/ets/pages/WeightChart.ets` | `McLineChart` with the last 10 values |
| `entry/src/main/ets/utils/RdbService.ets` | `app.db`, table `WEIGHT` (`ID`, `WEIGHT`) |
| `entry/src/main/ets/utils/PermissionManager.ets` | Bluetooth permission request |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Creates the table, exports `getGlobalContext()` |
| `entry/src/main/resources/base/profile/router_map.json` | Routes `Main`, `Records`, `WeightChart` |

## Before it runs

- A Mi Scale 2 that advertises as `MI SCALE2`. For another scale change `btName` and `parseWeight` in `Main.ets`.
- The scan starts as soon as the page appears, without waiting for the permission dialog. After granting Bluetooth on the first launch, restart the app.
- Without a scale the app stays on "Connecting"; tapping that text opens the records.

## Reading the scale

- Service `181D` (Weight Scale), characteristic `2A9D` (Weight Measurement), enabled with `setCharacteristicChangeIndication`.
- Byte 0 equal to `34` (0x22) means a stable reading in kg; bytes 1 and 2 are the weight, little endian, divided by 200.
- Every stable frame inserts a row, so one weighing can create several records.
- Only the connected state is handled; there is no reconnect and the GATT client is never closed.
- Records have no timestamp; order comes from `ID`.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch; BLE needs real Bluetooth. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- `pages/Index.ets`, `utils/WindowUtil.ets` and `utils/Logger.ets` are unused template code; do not build on them.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
