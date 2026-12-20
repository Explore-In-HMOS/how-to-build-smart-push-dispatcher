# How to Build Smart Push Dispatcher

HarmonyOS smart watch codelab for Push Kit. A scrollable menu with four buttons: `getToken()` shows the device push token, `getAAID()` shows the anonymous app ID, `getJWT()` signs a service account JWT on the watch (RSA-PSS SHA-256 with the Crypto Architecture Kit), and `pushMessage()` posts a test notification to the Push Kit REST API with that JWT and the watch's own token, then shows the response code and message. A `PushMessageAbility` registers `receiveMessage` handlers and a remote notification extension rewrites incoming notifications. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `routerMap` (`route_map.json`) |
| SDK | Target HarmonyOS 5.1.1(19), compatible 5.1.0(18) (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | Push Kit (`pushService`, `AAID`, `pushCommon`, `RemoteNotificationExtensionAbility`), Crypto Architecture Kit (`cryptoFramework`), Network Kit (`http`), Image Kit, Localization Kit (`resourceManager`), Ability Kit, ArkUI (`ArcScrollBar`), `@ohos.util` (Base64, TextEncoder) |
| Permissions | `ohos.permission.INTERNET` |
| Abilities | `EntryAbility` (UI), `PushMessageAbility` (skill `action.ohos.push.listener`, singleton), `RemoteNotificationExtAbility` (type `remoteNotification`), `EntryBackupAbility` |
| Bundle | `com.hmosdemos.wearable.how_to_build_smart_push_dispatcher` |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Menu with the four `NavigationButton`s; calls `HomeViewModel` and pushes the result page |
| `entry/src/main/ets/pages/PushToken.ets`, `AAID.ets`, `JWT.ets`, `PushMessage.ets` | Result pages (`NavDestination`, read the param with `getParamByName`) |
| `entry/src/main/ets/viewmodel/HomeViewModel.ets` | `getPushToken`, `getAAID`, `getJWT` (Base64URL, `convertPemKey`, `RSA|PSS|SHA256|MGF1_SHA256`, salt 32), `sendNotification` (POST, `testMessage: true`, category `MARKETING`) |
| `entry/src/main/ets/utils/Constants.ets` | JWT `header` (`kid`), `payload` (`iss`), `endpoint`, `privateKey` placeholders |
| `entry/src/main/ets/model/` | Request and response types (`PushRequestBody`, `Payload`, `NotificationBody`, `ClickAction`, `Target`, `PushOptions`, `PushResponse`, `JWTHeader`, `JWTPayload`) |
| `entry/src/main/ets/abilities/PushMessageAbility.ets` | `receiveMessage` for `DEFAULT` and `BACKGROUND` payloads (logs only) |
| `entry/src/main/ets/abilities/RemoteNotificationExtAbility.ets` | `onReceiveMessage`: replaces title and text, sets badge and an overlay icon from `startIcon` |

## Before it runs

- Register the app in AppGallery Connect with Push Kit enabled and the bundle name above; add the signing certificate fingerprint there.
- Fill the placeholders in `utils/Constants.ets` from a Push Kit service account key file (`private.json` from the API Console): `kid` (`your_kid`), `iss` (`your_iss`), `privateKey` (`YOUR_PRIVATE_KEY`, PEM; `\n` escapes are converted), and `<projectId>` in `endpoint`. Never commit the real values.
- Notification categories other than news and marketing need the self classification permission from Huawei (README, link to the Push Kit guide).
- The watch needs internet access and a Huawei ID signed in for token and AAID.

## Gotchas

- `module.json5` points `RemoteNotificationExtAbility` at `./ets/abilities/PushMessageAbility.ets`, not at `RemoteNotificationExtAbility.ets`; the extension class is never loaded until that is fixed.
- The returned `wantAgent` in the extension names `DemoAbility`, which does not exist.
- `getJWT` logs the full JWT and the start of the PEM key with `console.info`. Signing on the device means shipping the service account key in the app; do it only for this demo.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Push Kit needs a manual profile whose certificate fingerprint is registered in AGC.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a real watch (Push Kit needs device services). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`), `agconnect-services.json` or service account keys.
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
