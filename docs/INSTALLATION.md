# Installation

UEA requires Python 3.10 or newer and Git.

## One-time PyPI Trusted Publishing setup

Before creating the first `v0.1.0` tag, register this GitHub Actions publisher in your PyPI account:

1. Open [PyPI Trusted Publisher settings](https://pypi.org/manage/account/publishing/).
2. Add a **GitHub** publisher with these exact values:
   - PyPI project name: `universal-engineering-augmentation`
   - Owner: `aspire488`
   - Repository: `Universal-Engineering-Augmentation`
   - Workflow filename: `release.yml`
   - Environment: leave blank (the current workflow does not declare a GitHub environment).
3. Save the publisher. If the project already exists under your account, configure it from that project's **Manage → Publishing** page instead.

The publisher is pending until the first successful upload; it does not reserve an unused project name. PyPI's first-use flow creates the project when the trusted workflow publishes.

The release workflow already requests GitHub's OIDC `id-token: write` permission and uses the official PyPA publishing action. No PyPI API token or GitHub secret is required.

## Install from PyPI (after the first successful release)

Once the package has been published, install the CLI with:

```bash
uv tool install universal-engineering-augmentation
# or
pipx install universal-engineering-augmentation
```

The first PyPI publication is performed by the tagged release workflow using PyPI Trusted Publishing. Until a release is published, use the source-based installation below.

## Install with uv (recommended)

Install the project from GitHub directly:

```bash
uv tool install --from git+https://github.com/aspire488/Universal-Engineering-Augmentation.git universal-engineering-augmentation
```

Then run the CLI from any directory:

```bash
uea-verify /path/to/repository --level standard
```

The command emits a JSON verification report and exits with status 0 when no checks fail, or 1 when verification reports failures.

## Install with pipx

```bash
pipx install git+https://github.com/aspire488/Universal-Engineering-Augmentation.git
```

Then:

```bash
uea-verify . --level standard
```

## Development install

```bash
git clone https://github.com/aspire488/Universal-Engineering-Augmentation.git
cd Universal-Engineering-Augmentation
python -m pip install -e ".[dev]"
```

## Verification levels

| Level | Intent |
|---|---|
| `minimal` | Fast baseline checks |
| `standard` | Recommended everyday verification |
| `strict` | More demanding correctness checks |
| `security` | Security-oriented checks |
| `full` | Full verification profile |

Use `uea-verify --help` to inspect the installed command's arguments.

## Benchmarking

A source checkout is required to run the benchmark harness:

```bash
python benchmarks/run_benchmark.py
```

The harness emits JSON including Python version, platform, measured operations and explicit LLM telemetry availability. Timing results are machine-specific; compare runs on the same host and configuration. Do not interpret deterministic operation timings as measured token savings.

## Release status

The CLI is installable from the repository source tree. A tagged v0.1.0 release and a PyPI publication are separate release steps; check the repository Releases page before assuming either exists.
