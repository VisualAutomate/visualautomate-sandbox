# VisualAutomate plugin sandbox

The sandbox VisualAutomate runs plugins in, as a Docker image you can run on your own
machine. A step that passes here passes on the platform; one that leans on something only
your machine has fails here too.

```bash
npm install -g @visualautomate/cli
vsa test --docker      # once
vsa dev                # in the sandbox, again on every save
```

The CLI starts Docker if it is not running and fetches the image the first time.

## What is inside

`ghcr.io/visualautomate/plugin-sandbox` contains:

- **Node 24**, the version the platform runs plugin code on;
- **every npm package a plugin may `require`**, at the platform's versions and with its npm
  overrides, so a plugin that uses `lodash` or `dayjs` runs without `npm install`;
- **`@visualautomate/cli`**, which runs the plugin the way the platform does: the same
  manifest and code checks, the same `require`, the runner's globals and nothing else, the
  same rule for where `fetch` may go.

The image tag is the CLI version: CLI 0.9.0 runs `plugin-sandbox:0.9.0`. Keep them the same.

## Machine sizes

`vsa test --docker` and `vsa dev` start the image with the limits of one of the platform's
machines:

| Tier | CPU | Memory |
|---|---|---|
| `light` (default) | ¼ vCPU | 1 GB |
| `standard` | ½ vCPU | 4 GB |
| `boosted` | 1 vCPU | 6 GB |
| `high` | 2 vCPU | 8 GB |

`light` is what a run gets on the platform when nobody chose a machine, and all a free
account gets. Pick a bigger one for steps that do real work of their own, such as large
transforms:

```bash
vsa test --docker --tier standard
vsa dev --tier boosted
```

`max` is no longer offered, and runs as `high`. A step that runs out of memory is stopped, as
it would be on the platform, and the CLI says which tier would fit.

The container runs as a non-root user with no Linux capabilities, a read-only filesystem
apart from your project (mounted at `/work`) and a small `/tmp`, and nothing else from your
machine.

## Without the CLI

```bash
docker run --rm -v "$PWD:/work" --cpus 0.25 --memory 1g ghcr.io/visualautomate/plugin-sandbox:0.9.0 test
```

The entrypoint is `va`, so anything after the image name is a `va` command.

## VS Code

Copy [`devcontainer/devcontainer.json`](devcontainer/devcontainer.json) to
`.devcontainer/devcontainer.json` in your plugin's repository and choose **Reopen in
Container**. You work inside the image, with `va` on the PATH. Tier limits do not apply
there, because VS Code runs in the same container; use `vsa test --docker` for those.

## Not available locally

- `context.media`: ffmpeg runs on the platform, in a container of its own. Here it fails
  with a message saying so.
- `context.connections` and `context.ai`: connected accounts and VisualAutomate AI are for
  VisualAutomate's own apps only, so a step you build never has them, here or on the
  platform. `context.connections` is absent and `context.ai.run` throws.

Storage and state (including `increment`, `setIfAbsent`, `max`, `append` and `update`) work
locally, in memory; `--persist` keeps them between runs.

Contributing to this image: see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT
