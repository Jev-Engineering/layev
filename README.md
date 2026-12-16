<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="layev by Jev Engineering" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**Jev Engineering** · [All repositories](https://github.com/Jev-Engineering) · [Docs](docs/) · [Contributing](https://github.com/Jev-Engineering/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/Jev-Engineering/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<div align="center">

# Layev

<!-- showcase:badges:start -->
![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-E551BA?logo=python&logoColor=white)
![Type API service](https://img.shields.io/badge/type-API%20service-F386A1)
![License Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-64748B)
[![CI](https://github.com/Jev-Engineering/layev/actions/workflows/ci.yml/badge.svg)](https://github.com/Jev-Engineering/layev/actions/workflows/ci.yml)
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
<!-- showcase:tagline:generated sha256=f859f76ada2456d3fe84aec4f00d6fbdb44151eddbd5899ea50493aec5669467 -->
**Serve an open research API for parallel typed decisions and calibration inspired by Kev and Laya.**
<!-- showcase:tagline:end -->

</div>

---

## About

Layev is an open research implementation combining Kev's learned option scorer and shared-state question execution with Laya-inspired calibration and reward training. The Python package and CLI retain the `kev-laya` / `kev_laya` names. The code provides typed Choice, Score, and Noul decisions, bounded parallel question batches, training, evaluation, calibration, telemetry, and an Overwatch integration payload.

**Status:** The source has passed CPU fixture tests in its delivery environment. It is a research candidate, not a validated Jev replacement. Native Qwen/tokenizer and CUDA checks, trained 32k/64k context, general predictive quality, Jev-relative quality/cost/latency, and a complete live Overwatch pipeline remain open. See [the next-stage implementation prompt](docs/NEXT_STAGE_PROMPT.md) for the acceptance plan.

## Install

```bash
pip install .
```

## Quick Start

```bash
kev-laya --help
kev-laya-quality --help
```

## Notes

### Unreleased source-hardening work

The handoff recorded **280 passed, 5 skipped** on Linux CPU. A fresh Windows run
here also passed **280 tests with 5 skips**, including the real Rust byte-level
tokenizer test after correcting its trainer input type. These are separate from
the historical archive result. The strict 24-configuration audit,
exact interrupted/resumed continuation, real 16-row question batching, fresh
calibration/export and installed-wheel loopback checks have been exercised.
The guarded integration upgrade, source/index checks and group-aware uncertainty
reporting are documented in [release readiness](docs/RELEASE_READINESS.md).
See [current validation](docs/VALIDATION.md) and [environment boundaries](docs/ENVIRONMENTS.md).

These results do not close pinned Qwen/CUDA, trained 32k/64k context, representative
predictive quality, Jev comparison, or the full Overwatch backend/report/UI pipeline.
GitHub Actions CI runs the source-integrity checks and the full CPU model suite
on pull requests and on `main`, on Ubuntu and Windows with Python 3.12 and 3.13.
The repository's existing lock is retained unchanged.

### Layout

- `src/kev_laya/`: model, training, serving, telemetry, and checkpoint code.
- `tests/`: software and numerical regression tests.
- `integrations/overwatch/`: guarded adapter payload and instructions for the existing Overwatch application.
- `docs/`: architecture, telemetry, correctness, and validation notes. [The archive README (link-normalized copy)](docs/ARCHIVE_README.md) is retained for provenance; its relative evidence paths refer to the separate delivery ZIP.
- `licenses/` and `NOTICE`: upstream attribution and license texts.

The source came from `Kev_Laya_Correctness_Integration.zip` (delivery version `0.1.0+stage3`). That ZIP contains the larger historical evidence and trained fixture artifacts. Those artifacts and any private environment values are not part of this source repository. The [original 45-feature research matrix](docs/research/FEATURE_MATRIX.original.json) is preserved byte-for-byte with its [Layev evidence mapping](docs/research/layev-feature-mapping.json). The mapping records separate source, test, native, quality, and Jev evidence states. It does not establish Jev parity.

### Local setup

Use Python 3.12 or 3.13 in an environment separate from Overwatch. `requirements-cpu.lock` records the delivery's Linux CPU closure; it is not a validated Windows or CUDA lock.

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -e '.[dev]'
.\.venv\Scripts\python -m pytest -q
.\.venv\Scripts\python -m compileall -q src tests scripts
```

On POSIX, use `.venv/bin/python` in place of `.venv\Scripts\python`. Native requirements and prerequisites are described in [stage-three correctness](docs/STAGE3_CORRECTNESS.md). Do not run native training or cloud jobs without checking the required hardware, licensed data, and cost boundary.

The [Overwatch integration guide](integrations/overwatch/README.md) documents its separate supported Python and private dependency environment. The current Windows payload uses `ModelRunsView.tsx` to avoid a case-insensitive filename collision with `modelRuns.ts`.

## License

Apache-2.0. See [NOTICE](NOTICE) and the retained [Kev and Laya licenses](licenses/).

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
