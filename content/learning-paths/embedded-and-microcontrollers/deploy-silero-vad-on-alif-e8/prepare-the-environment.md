---
title: Prepare ExecuTorch and the E8 tools
description: Pin the source and vendor SDKs, install released export dependencies, and prepare the board connection.
weight: 3
layout: learningpathall
---

## Select the host and workspace

Use an Apple silicon Mac with Python 3.12, CMake, Ninja, Git, and ripgrep installed. Install [Zephyr SDK 0.17.0](https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.17.0) for macOS on Arm, including the Arm toolchain. Set its location below.

The upstream Silero example supplies the exporter and audio helpers. The application patch adds the E8 Zephyr target, on-board microphone capture, and display dashboard. It is a local port, so use the exact source and vendor revisions in this lesson when reproducing it.

Choose a new workspace and define the paths used throughout this Learning Path:

```bash
export ALIF_WORK="$HOME/silero-alif-e8"
export EXECUTORCH_ROOT="$ALIF_WORK/executorch"
export ZEPHYR_BASE="$ALIF_WORK/zephyr_alif"
export SDK_ALIF="$ALIF_WORK/sdk-alif"
export SILERO_OUTPUT="$ALIF_WORK/model-and-builds"
export SILERO_VALIDATION_BUILD="$SILERO_OUTPUT/build-validation"
export SILERO_LIVE_BUILD="$SILERO_OUTPUT/build-live"
export ZEPHYR_SDK_INSTALL_DIR=/absolute/path/to/zephyr-sdk-0.17.0
export ZEPHYR_TOOLCHAIN_VARIANT=zephyr
mkdir -p "$ALIF_WORK" "$SILERO_OUTPUT"
```

## Download the patch package and upstream sources

Download the [patch package](https://gitlab.arm.com/learning-code-examples/code-examples/-/tree/489e2a0693f6159ea19cd46e9229c3b752389652/learning-paths/embedded-and-microcontrollers/alif-e8-executorch-examples). It contains the changes to apply locally, the importer, and a shared programming helper. `PATCH-MANIFEST.json` lists the upstream versions and every added or modified file.

```bash
export CODE_EXAMPLES_REVISION=489e2a0693f6159ea19cd46e9229c3b752389652
export CODE_EXAMPLES_PATH=learning-paths/embedded-and-microcontrollers/alif-e8-executorch-examples
export ADAFRUIT_GFX="$ALIF_WORK/Adafruit-GFX-Library"
mkdir -p "$ALIF_WORK/code-examples"
curl --fail --location \
  "https://gitlab.arm.com/learning-code-examples/code-examples/-/archive/$CODE_EXAMPLES_REVISION/code-examples-$CODE_EXAMPLES_REVISION.tar.gz?path=$CODE_EXAMPLES_PATH" \
  --output "$ALIF_WORK/code-examples.tar.gz"
tar -xzf "$ALIF_WORK/code-examples.tar.gz" \
  -C "$ALIF_WORK/code-examples" --strip-components=1
export CODE_EXAMPLES_PACKAGE="$ALIF_WORK/code-examples/$CODE_EXAMPLES_PATH"
```

Clone each supplier repository at the matching revision:

```bash
git clone https://github.com/pytorch/executorch.git "$EXECUTORCH_ROOT"
git -C "$EXECUTORCH_ROOT" checkout --detach 12dac4aa042b66a7229e8d7d3af2bdde8c9f262f
git clone https://github.com/alifsemi/zephyr_alif.git "$ZEPHYR_BASE"
git -C "$ZEPHYR_BASE" checkout --detach f002a4d8499c35fc70ec4d5324faa7b01c152c72
git clone https://github.com/alifsemi/sdk-alif.git "$SDK_ALIF"
git -C "$SDK_ALIF" checkout --detach 1db82c9d0cc594e2b548a13699e8a4157e6dcd4c
git clone https://github.com/adafruit/Adafruit-GFX-Library.git "$ADAFRUIT_GFX"
git -C "$ADAFRUIT_GFX" checkout --detach 8cbe21c0a08d4d55af1784dd9411acd17fce2b76
```

Check the package hashes, upstream revisions, font source, and patch applicability before making local changes:

```bash
python3.12 "$CODE_EXAMPLES_PACKAGE/install_sources.py" silero \
  --executorch-root "$EXECUTORCH_ROOT" \
  --zephyr-base "$ZEPHYR_BASE" --sdk-alif "$SDK_ALIF" \
  --adafruit-gfx "$ADAFRUIT_GFX"
```

The output ends with:

```output
No files changed. Repeat with --apply to install the source.
```

Apply the checked patches locally, then initialize the ExecuTorch submodules:

```bash
python3.12 "$CODE_EXAMPLES_PACKAGE/install_sources.py" silero \
  --executorch-root "$EXECUTORCH_ROOT" \
  --zephyr-base "$ZEPHYR_BASE" --sdk-alif "$SDK_ALIF" \
  --adafruit-gfx "$ADAFRUIT_GFX" --apply
git -C "$EXECUTORCH_ROOT" submodule update --init --recursive
export MRAM_HELPER="$CODE_EXAMPLES_PACKAGE/tools/prepare_mram_programming.py"
```

The patches add the application to the ExecuTorch checkout and pin the vendor `west.yml` before `west update`. The importer generates the font header from the separate Adafruit checkout and retains its license in the application directory. It does not build or program firmware. Use fresh checkouts for another import.

## Install released Python dependencies

Create an isolated environment for export and firmware code generation:

```bash
python3.12 -m venv "$ALIF_WORK/.venv"
source "$ALIF_WORK/.venv/bin/activate"
python -m pip install "torch==2.14.0" \
  --index-url https://download.pytorch.org/whl/cpu
python -m pip install "executorch[ethos_u]==1.5.1" \
  "torchao==0.18.0" "cmake<4" "west==1.5.0" fdt pytest
python -m pip install -r "$ZEPHYR_BASE/scripts/requirements-base.txt"
python -m pip check
```

These are released packages. The wheel supplies host export and code-generation components; the pinned source supplies the example scripts and the C++ runtime built for Zephyr. Keep this environment active for both operations. The source revision and wheel version are separate pins, so retain the model/firmware validation results for this combination.

The vendor base requirements supply the firmware build tools. The `ethos_u` extra installs Vela and TOSA tooling. This board workflow uses the Zephyr SDK compiler and does not require an FVP installation. Do not run the source tree's general nightly dependency installer over this environment.

## Initialize the vendor west workspace

Initialize west once in the new workspace, resolve the vendor modules, and save the resolved versions:

```bash
cd "$ALIF_WORK"
west init -l "$ZEPHYR_BASE"
west update
west zephyr-export
west manifest --freeze --active-only > "$SILERO_OUTPUT/west-manifest.yml"
python -m pip freeze > "$SILERO_OUTPUT/python-requirements.txt"
cd "$EXECUTORCH_ROOT"
```

If resuming an existing workspace, verify its manifest instead of initializing it again. The importer has already patched the vendor manifest to pin all 58 active projects. Save the resolved manifest above with each build.

## Prepare the board tools

Install Alif Security Toolkit for your E8 silicon revision and SEGGER J-Link. Follow the Security Toolkit and debug-probe portions of the [E8 board setup guide](https://learn.arm.com/learning-paths/embedded-and-microcontrollers/alif-image-classification/board-setup/). Its CMSIS application build is a separate example.

With board power disconnected, retain the vendor jumper settings and verify that **SW3 (JLOB) is set to EN**, as shown in Figure 1 of the [official Alif DK-E8 User Guide (AUGD0023)](https://alifsemi.com/download/AUGD0023). Connect the board's **PRG USB** port with a data-capable cable and confirm that the host discovers the J-Link probe and serial device.

SW3 enables the onboard J-Link block. The separate SW4 selector routes the USB-to-UART bridge to **UART4** for the HP console at 115200 baud, 8N1, or **SEUART** for Security Toolkit ISP programming. This Learning Path programs application MRAM through J-Link SWD, which is independent of SW4. Close applications holding SEUART before using ISP programming.

Set the installed tool locations and HP device:

```bash
export ALIF_SE_TOOLS_DIR=/absolute/path/to/alif-security-toolkit
export JLINK_COMMANDER=/absolute/path/to/JLinkExe
export ALIF_DEVICE=AE822FA0E5597LS0_M55_HP
test -d "$ALIF_SE_TOOLS_DIR/build/config"
test -x "$JLINK_COMMANDER"
command -v west
```

This workflow targets the tested E8 revision A0 device, `AE822FA0E5597LS0`. Select that silicon revision in the Security Toolkit. The full device name above selects the HP core. Other silicon revisions require separately validated board and tool configurations.

## What you've accomplished

You have selected the source, E8 vendor revisions, released Python packages, and board tools. Next, generate the quantized streaming model and its matching probability reference.
