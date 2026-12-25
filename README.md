<div align="center">

<img src="assets/icon.png" alt="OneShot logo: a cheetah head in white on black" width="180">

<h1>OneShot</h1>

<h3>Describe an app. Get an app.</h3>

<p>
A mobile app that turns a plain-language description into a working mini-app<br>
and runs it right inside your phone.
</p>

<p>
<a href="#the-core-idea-compiling-apps-on-the-device">Core idea</a> &nbsp;·&nbsp;
<a href="#how-it-works-end-to-end">How it works</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#getting-started">Getting started</a> &nbsp;·&nbsp;
<a href="#architecture">Architecture</a> &nbsp;·&nbsp;
<a href="#building-for-the-app-store">App Store</a>
</p>

<img alt="Expo" src="https://img.shields.io/badge/Expo_53-111111?style=flat-square&logo=expo&logoColor=white">
<img alt="React Native" src="https://img.shields.io/badge/React_Native-111111?style=flat-square&logo=react&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=white">
<img alt="InstantDB" src="https://img.shields.io/badge/InstantDB-111111?style=flat-square">
<img alt="NativeWind" src="https://img.shields.io/badge/NativeWind-111111?style=flat-square">
<img alt="iOS and Android" src="https://img.shields.io/badge/iOS_%7C_Android-111111?style=flat-square">

</div>

<br>

<img src="docs/images/hero.svg" alt="Conceptual illustration: the text 'a tip calculator for dinner with friends' becomes an app running on a phone. Not a screenshot." width="100%">

---

## Meet OneShot

OneShot is an Expo / React Native app for iOS and Android. You write what you want, such as "a tip calculator" or "a habit tracker", and a generation server returns the code for it. OneShot compiles that code **on your device, with Babel,** and renders it on the spot, inside the app itself. Every app you create is saved to your account, so you can reopen, edit or delete it later.

<br>

## The core idea: compiling apps on the device

The heart of OneShot is how generated apps run. The server returns plain source text, and the phone turns it into a live screen with no build step, no new binary and no trip through an app store.

The approach was built about two years ago, as a way to run model-generated code as a real native screen inside an existing app. The steps below show exactly how it works.

### The mechanism

`executeAppCode` in `src/utils/codeExecutor.ts` runs these steps every time a saved app is opened:

1. **Compile.** The source string goes through [`@babel/standalone`](https://babeljs.io/docs/babel-standalone), the in-app build of Babel, with the `react` and `typescript` presets. That turns JSX and TypeScript into plain JavaScript. The `transform-modules-commonjs` plugin rewrites `import` and `export` statements into CommonJS.
2. **Provide a tiny module system.** The compiled code is wrapped in a small shim that defines `module` and `exports` and a custom `require`. That `require` resolves only `react` and `react-native` (backed by a fixed set of React Native components such as `View`, `Text`, `TouchableOpacity`, `ScrollView`, `TextInput` and `Alert`) and throws `Module not found` for anything else.
3. **Evaluate.** The wrapped code is evaluated with `new Function`, and the real `React` and React Native components are passed in as arguments, so the generated app uses the same primitives as OneShot itself.
4. **Render.** The default export is the generated component. `React.createElement` turns it into an element, and the app view renders it inside a scrollable container.
5. **Fail visibly.** Any compile or runtime error is caught and shown on screen as `Error: ...` instead of crashing the host app.

```text
source string ─▶ Babel (JSX + TypeScript ─▶ CommonJS) ─▶ module shim ─▶ new Function ─▶ React element ─▶ on screen
```

### Why it mattered

- **Apps are data, not binaries.** A generated app is a string stored in the `appslist` entity in InstantDB, so creating one is a database write, not a build.
- **Instant feedback.** Describe, generate, and run within one session, with no per-app build or app store submission.
- **Native, not a web view.** The result is real React Native components sharing the host app's runtime, on both iOS and Android.
- **A contract the generator can follow.** Because imports are limited to a known set, `instructions.txt` can tell the code generator exactly what it may use, which keeps generated apps runnable.

### Boundaries

- The limited `require` controls which modules generated code can import. It is not a security sandbox: code run through `new Function` executes with the host app's privileges. Treat generated code accordingly, and see `instructions.txt` for the rules given to the generator.
- Anything outside the exposed React and React Native components is unavailable to generated apps.

<br>

## How it works (end to end)

<img src="docs/images/flow.svg" alt="Five-step flow: describe your idea, generate component code via POST /create_app, save it in InstantDB's appslist entity, compile on-device with Babel standalone, and run it inside OneShot." width="100%">

| Step | What happens |
|:---|:---|
| **01 · Describe** | You enter an app name and description in the Add App screen |
| **02 · Generate** | The app calls the generation server, which returns component code |
| **03 · Save** | The code is stored in InstantDB in the `appslist` entity (`appname`, `appdesc`, `code`, `logo`, `creatorId`) |
| **04 · Run** | `src/utils/codeExecutor.ts` transforms the code with `@babel/standalone` and renders it as a component |

The generation server is a separate project and is not part of this repository. Its URL is configured as `extra.apiUrl` in `app.json` and as a `SERVER_URL` constant in the files under `src/` that call it. Point them at your own deployment if you run one.

<br>

## Features

<table>
<tr>
<td width="50%" valign="top">

<h3>Generate from a description</h3>
<p>Send your idea to the generation server (<code>POST /create_app</code>) and get React Native component code back.</p>

</td>
<td width="50%" valign="top">

<h3>Run it in place</h3>
<p>Generated code is compiled with Babel and rendered inside the app. It can import only from <code>react</code> and <code>react-native</code>.</p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>Your own library</h3>
<p>Each app is saved with a name, description, code and an optional logo picked from your photos or camera.</p>

</td>
<td width="50%" valign="top">

<h3>Private by default</h3>
<p>InstantDB permission rules (<code>src/instant.perms.ts</code>) let a user view, create, update and delete only the apps they created.</p>

</td>
</tr>
</table>

| Capability | Details |
|:---|:---|
| **Passwordless sign-in** | Email magic-code login through InstantDB auth |
| **Account control** | Settings include sign-out and in-app account deletion |
| **Consistent look** | Generated apps follow a black-and-white style guide (`instructions.txt`) |

### Screens

| Screen | File | Role |
|:---|:---|:---|
| **Login** | `src/components/screens/login.tsx` | Email and magic-code sign-in |
| **Home** | `src/components/screens/home.tsx` | Your saved apps, with delete |
| **Add app** | `src/components/screens/addapp.tsx` | Name, describe, optional logo, then generate |
| **App view** | `src/components/screens/addedappid.tsx` | Runs a saved app via `executeAppCode`; includes sign-out |
| **Loading** | `src/components/screens/loading.tsx` | Animated splash while the app starts |
| **Settings** | `src/components/screens/settings.tsx` | Sign out and delete account |

<br>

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

<br>

## Architecture

<img src="docs/images/architecture.svg" alt="Architecture diagram: the OneShot app (screens and the Babel-based code executor) talks to InstantDB for sign-in and reading and writing apps, and to a separate generation server via POST /create_app, which returns component code." width="100%">

<br>

## Building for the App Store

`BUILD_INSTRUCTIONS.md` walks through the EAS flow:

```sh
eas build --platform ios --profile production
eas submit --platform ios
```

`eas.json` defines `development`, `preview` and `production` profiles.

<br>

## Project structure

```
src/
  app/                  Expo Router entry, layout and InstantDB client (db.ts)
  components/screens/   login, home, addapp, addedappid, loading, settings
  utils/                codeExecutor (Babel runtime), codefetch (server calls)
  instant.schema.ts     appslist entity
  instant.perms.ts      per-owner permission rules
assets/                 App icon and splash image
ios/  android/          Native projects
instructions.txt        Style rules given to the code generator
instant-rules.md        InstantDB reference notes used during development
```

## Built with

| Layer | Technologies |
|:---|:---|
| **App** | Expo 53 · Expo Router 5 · React 19 · React Native 0.79 · TypeScript |
| **Styling** | NativeWind 4 · Tailwind CSS 3 |
| **Data & auth** | InstantDB |
| **Runtime compilation** | Babel standalone |

## License

No license file is included in this repository.
