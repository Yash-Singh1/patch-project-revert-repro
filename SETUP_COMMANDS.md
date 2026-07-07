# Setup commands

These are the commands used to create this repro from Expo's starter template.

```sh
mkdir -p ~/p/sandbox/patch-project-monorepo-repro-latest
cd ~/p/sandbox/patch-project-monorepo-repro-latest

pnpm create expo-app@latest . --template blank-typescript --no-install --no-agents-md
git init
```

Then add `patch-project@57.0.4`, the `patch-project` config plugin, the repro
scripts, and the iOS bundle identifier:

```json
// package.json additions
{
  "packageManager": "pnpm@10.24.0",
  "devDependencies": {
    "patch-project": "57.0.4"
  },
  "scripts": {
    "repro": "pnpm run repro:reset && pnpm run repro:prebuild:clean && pnpm run repro:check && pnpm run repro:prebuild:no-clean",
    "repro:reset": "rm -rf ios",
    "repro:generate": "pnpm exec patch-project --platform ios",
    "repro:prebuild:clean": "pnpm exec expo prebuild --platform ios --no-install",
    "repro:prebuild:no-clean": "pnpm exec expo prebuild --platform ios --no-install --no-clean",
    "repro:check": "rg -n \"PatchProjectIdempotencyRepro|expected-from-cng-patch\" ios/patchprojectmonoreporeprolatest/AppDelegate.swift",
    "repro:manual-apply": "git apply --verbose --ignore-whitespace cng-patches/*.patch"
  }
}
```

```json
// app.json additions
{
  "expo": {
    "ios": {
      "bundleIdentifier": "com.patchproject.toplevelrepro"
    },
    "plugins": [
      "patch-project"
    ]
  }
}
```

Install and create the native baseline:

```sh
pnpm install
pnpm exec expo prebuild --platform ios
```

Make this native-only edit in `ios/patchprojectmonoreporeprolatest/AppDelegate.swift`:

```swift
class ReactNativeDelegate: ExpoReactNativeFactoryDelegate {
  // Extension point for config-plugins
  // PatchProjectIdempotencyRepro: expected-from-cng-patch
```

Generate the CNG patch:

```sh
pnpm exec patch-project --platform ios
```

Verify the bug:

```sh
pnpm run repro
```

Expected failure from the final `--no-clean` prebuild:

```text
error: patch failed: ios/patchprojectmonoreporeprolatest/AppDelegate.swift:53
error: ios/patchprojectmonoreporeprolatest/AppDelegate.swift: patch does not apply
```
