# CarSim / bayenv Windows Builder

This repository builds a Windows x64 Python wheel for the Python bindings in
[bubbabjh2/bayarea-driving-env](https://github.com/bubbabjh2/bayarea-driving-env).

The upstream project is checked out by the build service at build time. This
repository does not copy or replace the upstream source.

## Build with AppVeyor

The recommended alternative to GitHub Actions is AppVeyor's free Open Source
plan for public projects. It provides Windows build machines and supports
Python 3.12 and Visual Studio build tools. The AppVeyor configuration is
`appveyor.yml` in this repository.

1. Sign in to [AppVeyor](https://ci.appveyor.com/) using your GitHub account.
2. Authorize access to **public repositories only** when offered that choice.
3. Add the public `thdev-afk/carsim` repository as an AppVeyor project.
4. AppVeyor should detect `appveyor.yml` and start a build on the Windows image.
5. When the build succeeds, open its **Artifacts** section and download
   `bayenv-windows-python312`.

The free Open Source plan lists unlimited public projects and one concurrent
job. AppVeyor documents a 60-minute maximum per build job. Select the free
Open Source plan; do not start a paid trial or enter payment details for this
project.

## Install on the Windows computer

Use the existing 64-bit Python 3.12 installation:

```cmd
py -3.12 -m pip install "C:\\path\\to\\the\\downloaded\\bayenv-....whl"
```

Pip installs the wheel's declared Python dependencies automatically.

## World data is separate

The wheel contains the compiled Python/Rust extension, not the Bay Area world
data. Download or clone the upstream repository as well, and keep its `data`
folder available. Pass that folder's path when creating the environment, for
example:

```python
import bayenv

env = bayenv.Env(r"E:\\BayAreaDrivingEnv\\data", n_cars=500, backend="cpu")
```

See the upstream README and `rust/README.md` for the full API and data
requirements. Preserve the upstream MIT license and map-data attributions when
redistributing any of its code or data.

## GitHub Actions fallback

The `.github/workflows` directory retains the earlier GitHub Actions build and
runner diagnostic workflows. They are not required when using AppVeyor.
