# rn-expo

An [Expo](https://expo.dev) app for Android, iOS, and web, created with [`create-expo-app`](https://www.npmjs.com/package/create-expo-app).

## Get started

1. Install dependencies

   ```bash
   pnpm install
   ```

2. Start the app

   ```bash
   pnpm dev
   ```

In the output, you'll find options to open the app in a

- [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
- [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/)
- [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo
- web browser

Start editing in `App.tsx`.

## Backend

The app reads recipes from the [`express-drizzle`](../express-drizzle) API. Start it with `pnpm dev` in that folder before starting the app.

In development the app finds the API on port 4000 of the machine running the Expo dev server, so it works from a simulator, emulator, or phone on the same network. To use another API (required for production builds, e.g. the APK), set it in `.env`:

```bash
EXPO_PUBLIC_API_URL=https://your-api.example.com
```

The API client lives in `src/lib/api.ts`.

## Scripts

| Command                | Description                                  |
| ---------------------- | -------------------------------------------- |
| `pnpm start`           | Start the dev server                         |
| `pnpm dev`             | Start the dev server                         |
| `pnpm dev:web`         | Start and open in a web browser              |
| `pnpm dev:android`     | Start and open on Android                    |
| `pnpm dev:ios`         | Start and open on iOS                        |
| `pnpm lint`            | Lint and check formatting (ESLint, Prettier) |
| `pnpm test`            | Run unit tests (Jest)                        |
| `pnpm test:e2e:web`    | Run web end-to-end tests (Playwright)        |
| `pnpm test:e2e:mobile` | Run mobile end-to-end tests (Maestro)        |
| `pnpm build:apk`       | Build an installable Android APK (EAS)       |

`pnpm test:e2e:mobile` needs the [Maestro CLI](https://docs.maestro.dev/maestro-cli/how-to-install-maestro-cli) and the app installed on an emulator or simulator.

## Build an APK

```bash
pnpm build:apk
```

Builds an installable Android APK with [EAS Build](https://docs.expo.dev/build/introduction/).

On every push to `main` (including merged PRs), the GitHub Actions workflow in `.github/workflows/release-apk.yml` builds an APK on the GitHub runner (`eas build --local`, so it doesn't use the EAS build quota) and publishes it as the latest GitHub Release. The newest APK is always at:

https://github.com/paopapaopao/rn-expo/releases/latest/download/rn-expo.apk

The workflow needs an Expo access token saved as the `EXPO_TOKEN` repository secret. APKs built with the `preview` profile use the deployed API set in `eas.json`.

## Learn more

- [Expo documentation](https://docs.expo.dev/): Learn fundamentals, or go into advanced topics with our [guides](https://docs.expo.dev/guides).
- [Learn Expo tutorial](https://docs.expo.dev/tutorial/introduction/): Follow a step-by-step tutorial where you'll create a project that runs on Android, iOS, and the web.
