# How to Initiate Phone Calls with Telephony Kit

HarmonyOS smart watch codelab that starts a phone call through the system dialer. The single page has one button that calls a fixed number with `call.makeCall`, after checking `canIUse('SystemCapability.Telephony.CallManager')` and `call.hasVoiceCapability()`; errors are shown in red under the button. `TelephonyService` also offers `hasSimCard` (`sim.hasSimCard(0)`), which the page does not call. Because the system dialer places the call, the app needs no call permission. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one page |
| SDK | Target HarmonyOS 6.1.1(24), compatible 6.0.0(20) (`build-profile.json5`) |
| Kits | Telephony Kit (`call`, `sim`), Basic Services Kit (`BusinessError`) |
| Permissions | None |
| Tested on | Huawei Watch 5/6, Huawei Watch Ultimate 2, Huawei Watch Kids X1 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/services/TelephonyService.ets` | `initiateCall(phoneNumber)` and `hasSimCard()`, both guarded with `canIUse` |
| `entry/src/main/ets/pages/Index.ets` | `CallExample`: call button and status text; number in `phoneNumber` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `pages/Index` |

## Before it runs

- `phoneNumber` in `pages/Index.ets` is the placeholder `+1234567890`; set a real number to test.
- The watch needs voice capability (an eSIM or cellular model, or a watch that hands calls to the paired phone). When `hasVoiceCapability()` is false, `initiateCall` returns without doing anything or showing an error.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch; the emulator has no telephony. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit real phone numbers or signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
