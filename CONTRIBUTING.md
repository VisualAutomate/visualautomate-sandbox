# Contributing

Requires Docker and Node 20 or newer.

```bash
npm install
npm run generate        # image/package.json and its lockfile, from @visualautomate/plugin-sdk
npm run build -- --cli 0.9.0
npm run smoke           # real plugins through `va test --docker` against the image
```

`npm run generate` takes the allowed packages, their versions and the npm overrides from the
version of `@visualautomate/plugin-sdk` in `package.json`. The SDK takes them from the platform,
so the order is: SDK release, then this image at the same version. Where containers cannot reach
the registry, `node scripts/generate-packages.mjs --host` runs the lockfile's install with this
machine's npm instead.

To test a CLI that is not published yet, pack it and build from the tarball:

```bash
npm run build -- --cli-tarball ../visualautomate-sdk/visualautomate-cli-0.9.0.tgz
VA_CLI=../visualautomate-sdk/packages/cli/dist/index.js npm run smoke
```

Releasing: Actions → Release image → Run workflow, with the published CLI version. It builds,
runs the smoke test and pushes `:<version>` and `:latest` to ghcr.io.
