# CarSim / bayenv Windows Builder

This repository builds a Windows x64 Python wheel for the Python bindings in
[bubbabjh2/bayarea-driving-env](https://github.com/bubbabjh2/bayarea-driving-env).

The upstream project is checked out by the GitHub Actions workflow at build time.
This repository does not copy or replace the upstream source.

## Build

1. Open the **Actions** tab.
2. Select **Build Windows Python Wheel**.
3. Select **Run workflow** and run it from the `main` branch.
4. Open the completed run and download the `bayenv-windows-python312` artifact.

The artifact contains a `.whl` file built on a GitHub-hosted Windows x64 runner
with Python 3.12 and the stable Rust MSVC toolchain. The workflow also installs
the wheel and checks that `import bayenv` succeeds before uploading it.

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
requirements. Preserve the upstream MIT license and data attributions when
redistributing any of its code or data.
