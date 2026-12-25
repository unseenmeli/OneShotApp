<div align="center">

<h1>OneShot</h1>

<h3>Describe an app. Get an app.</h3>

<p>
A mobile app that turns a plain-language description into a working mini-app<br>
and runs it right inside the phone.
</p>

<img alt="Expo" src="https://img.shields.io/badge/Expo-111111?style=flat-square&logo=expo&logoColor=white">
<img alt="React Native" src="https://img.shields.io/badge/React_Native-111111?style=flat-square&logo=react&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=white">
<img alt="InstantDB" src="https://img.shields.io/badge/InstantDB-111111?style=flat-square">
<img alt="NativeWind" src="https://img.shields.io/badge/NativeWind-111111?style=flat-square">

</div>

---

## Meet OneShot

OneShot is an Expo / React Native app for iOS and Android. You describe an app idea, a backend service generates the code for it, and OneShot compiles and renders the result on the spot. Generated apps are saved to your account so you can reopen, edit or delete them later.

## Features

- **Generate from a description.** The app sends your description to a generation server (`POST /create_app`) and receives React Native component code.
- **Run it in place.** `src/utils/codeExecutor.ts` transforms the generated code with `@babel/standalone` and renders it as a component. Generated code can import only from `react` and `react-native`.
- **Your own library.** Each app is stored with a name, description, code and optional logo (picked from your photos or camera).
- **Private by default.** The InstantDB permission rules in `src/instant.perms.ts` let a user view, create, update and delete only the apps they created.
- **Passwordless sign-in.** Email magic-code login through InstantDB auth.
- **Account control.** Settings include sign-out and in-app account deletion.
- **Consistent look.** Generated apps follow a black-and-white style guide (`instructions.txt`).

## How it works

| Step | What happens |
|:---|:---|
| **01 · Describe** | You write what you want in the Add App screen |
| **02 · Generate** | The app calls the generation server, which returns component code |
| **03 · Save** | The code is stored in InstantDB in the `appslist` entity (`appname`, `appdesc`, `code`, `logo`, `creatorId`) |
| **04 · Run** | The code is compiled on-device with Babel and rendered inside OneShot |

The generation server is a separate project and is not part of this repository. Its URL is configured as `extra.apiUrl` in `app.json` and as a `SERVER_URL` constant in the files under `src/` that call it. Point them at your own deployment if you run one.

## Getting started

**Requirements:** Node.js and npm, plus Xcode or Android Studio for native builds. The project uses Expo SDK 53, so a development build (the `development` profile in `eas.json`) is the safer route than Expo Go.

```sh
npm install
npx expo start      # start the dev server
npm run ios         # expo run:ios
npm run android     # expo run:android
npm run web         # expo start --web
```

### Configuration

- **InstantDB app ID:** set in `src/app/db.ts` (`APP_ID`). To use your own backend, create an app at [instantdb.com](https://www.instantdb.com), replace it with `<YOUR_INSTANT_APP_ID>`, and push `src/instant.schema.ts` and `src/instant.perms.ts` with the Instant CLI.
- **Generation server:** see `extra.apiUrl` in `app.json` and the `SERVER_URL` constants.
- **Bundle identifiers and EAS project ID** in `app.json` belong to the original author; replace them before building under your own account.

## Building for the App Store

`BUILD_INSTRUCTIONS.md` walks through the EAS flow:

```sh
eas build --platform ios --profile production
eas submit --platform ios
```

`eas.json` defines `development`, `preview` and `production` profiles.

## Project structure

```
src/
  app/                  Expo Router entry, layout and InstantDB client (db.ts)
  components/screens/   login, home, addapp, addedappid, loading, settings
  utils/                codeExecutor (Babel runtime), codefetch (server calls)
  instant.schema.ts     appslist entity
  instant.perms.ts      per-owner permission rules
ios/  android/          Native projects
instructions.txt        Style rules given to the code generator
instant-rules.md        InstantDB reference notes used during development
```

## Built with

Expo 53 · Expo Router 5 · React 19 · React Native 0.79 · NativeWind 4 · InstantDB · Babel standalone

## License

No license file is included in this repository.
