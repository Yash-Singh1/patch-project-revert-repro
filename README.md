# patch-project idempotency repro

Minimal top-level Expo repro for the `patch-project@57.0.4` idempotency bug.

This project intentionally has monorepo support disabled:

- no `apps/*` package
- no `pnpm-workspace.yaml`
- no workspace root package
- `package.json`, `app.json`, `ios`, and `cng-patches` are all in this directory

The patch modifies a native file that survives `expo prebuild --no-clean`:

```text
ios/patchprojectmonoreporeprolatest/AppDelegate.swift
```

Run the repro:

```sh
pnpm run repro
```

Observed result:

1. A clean prebuild succeeds and applies the CNG patch.
2. The marker is present in `AppDelegate.swift`.
3. A second prebuild with `--no-clean` fails because `patch-project` tries to apply the same patch again.

Failure:

```text
error: patch failed: ios/patchprojectmonoreporeprolatest/AppDelegate.swift:53
error: ios/patchprojectmonoreporeprolatest/AppDelegate.swift: patch does not apply
```

The generated patch is:

```text
cng-patches/ios+6c320ff91a308ca51e42e41a8355101d.patch
```

Latest versions checked on 2026-07-07:

```text
patch-project: 57.0.4
expo: 57.0.4
create-expo-app: latest
pnpm: 10.24.0
```
