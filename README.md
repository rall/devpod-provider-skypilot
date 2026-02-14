# devpod-provider-skypilot

A [DevPod](https://devpod.sh/) provider that uses [SkyPilot](https://skypilot.readthedocs.io/) to launch dev environments on GPU VMs across any cloud.

## Supported Clouds

- Lambda Cloud (default)
- GCP
- AWS
- Azure

## Prerequisites

- [DevPod](https://devpod.sh/) installed
- [SkyPilot](https://skypilot.readthedocs.io/) CLI installed: `uv tool install 'skypilot[lambda]'`
- Cloud credentials configured: `sky check`

## Install

```bash
devpod provider add rall/devpod-provider-skypilot
```

## Usage

```bash
# Launch a dev environment on a Lambda GPU VM
devpod up github.com/your/repo --provider skypilot

# With a specific devcontainer
devpod up github.com/your/repo --provider skypilot \
  --devcontainer-path .devcontainer/gpu/devcontainer.json

# Custom GPU and cloud
devpod provider update skypilot -o CLOUD=gcp -o ACCELERATORS=A100:1
devpod up github.com/your/repo --provider skypilot
```

## Options

| Option | Default | Description |
|--------|---------|-------------|
| `CLOUD` | `lambda` | Cloud provider (lambda, gcp, aws, azure) |
| `ACCELERATORS` | `A100:1,H100:1,A10:1` | GPU spec in SkyPilot format (comma-separated for fallback) |
| `REGION` | (auto) | Cloud region |
| `IDLE_TIMEOUT` | `0` | Auto-stop after N minutes idle (0 = disabled) |
| `SKY_CONFIG` | | Path to custom sky YAML (overrides generated config) |

## How It Works

1. **create** — Generates a SkyPilot YAML from options (or uses a custom one), runs `sky launch`, extracts SSH connection info
2. **start/stop** — Maps to `sky start`/`sky stop` (cloud-dependent)
3. **delete** — Runs `sky down` to terminate the VM
4. **command** — Executes commands over SSH using SkyPilot-managed keys

## License

Apache-2.0
