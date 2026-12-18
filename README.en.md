# TURAN FORGE

[Türkçe dokümantasyon](README.md) · [Releases](https://github.com/AlperenKALAYCI/TURAN-FORGE/releases) · [GitHub Issues](https://github.com/AlperenKALAYCI/TURAN-FORGE/issues)

**Local AI model training and experiment management for Windows.** TURAN FORGE brings dataset preparation, training plans, hardware monitoring, and evaluation into one desktop app. TURAN FORGE is the application; TURAN Coder is a separate model project.

> **Distribution note:** v2.0.0 includes the user interface and runtime components. It does not include the model project, weights, tokenizer, datasets, or private settings. The package alone is not enough to start training.

## Download

| Package | When to choose it |
| --- | --- |
| [Windows x64 installer](https://github.com/AlperenKALAYCI/TURAN-FORGE/releases/download/v2.0.0/TURAN_FORGE_2_0_0_Windows_x64_Kurulum.exe) | Standard installation. Uses a separate version folder under an existing `E:\TURAN_Coder` directory. |
| [Windows x64 portable ZIP](https://github.com/AlperenKALAYCI/TURAN-FORGE/releases/download/v2.0.0/TURAN_FORGE_2_0_0_Windows_x64.zip) | Use without running an installer. Extract the entire ZIP to a new folder and open `TURAN_FORGE.exe`. |

Choose either package. The downloads are unsigned. Compare the download’s SHA-256 hash to the [published checksums](SHA256SUMS-v2.0.0.txt); a matching checksum does not replace a publisher’s digital signature. GitHub’s automatically generated **Source code** archives contain only this distribution repository’s documentation.

## What you can do

| Area | In-app tools |
| --- | --- |
| **Data and tokenizer** | Prepare and filter datasets, separate training and validation data, and manage tokenizers. |
| **Training and experiments** | Plan pretraining and fine-tuning, browse run history and checkpoints, and resume supported runs. |
| **Evaluation** | Inspect model output and run results, compare experiments, and run functional tests in a compatible environment. |
| **Monitoring and automation** | Monitor CPU, RAM, and GPU usage, schedule runs, and manage hardware. The application must stay open for automation. |

Advanced workflows (SFT, DPO, LoRA, Docker-based functional tests, and remote GPU management) require compatible project files and a suitable runtime. A feature appearing in the interface does not mean it has been validated on every hardware configuration or that all inputs are bundled.

## Getting started

1. **Prepare your environment:** Windows x64, **.NET 8 Desktop Runtime x64**, **CPython 3.13 x64**, and `torch`, `numpy`, `tokenizers`, and `safetensors` in the selected Python environment. Training requires a CUDA-capable NVIDIA GPU and a CUDA-enabled PyTorch build. Docker-based functional tests also require Docker’s **Linux engine** to be running.
2. Launch the app. Press **F1** to select the Python executable, the compatible project root, and the dataset root. Save your settings and reopen the app.
3. Press **Ctrl+Shift+H** to verify the package and environment. This check does not start a real training run. If the project check fails, confirm that the model definition, configuration, and tokenizer belong to the same project.
4. Check the GPU with **F4**. Open a new training plan with **Ctrl+E**, select separate training and validation data, confirm you have enough disk space, and run the plan’s **preflight check**. In this version, the project workspace for real training must be on **E:**.
5. Resume runs from a developer build in the same version that created them. Create a new plan in this user release instead of overwriting old weights.

## Validation and support

Release acceptance included a small single-GPU CUDA/FP16 operation and a synthetic resume test. Long real-data training, Docker functional tests, physical multi-GPU setups, and live remote-server workflows have not been validated end to end. These checks do not measure code generation quality.

When reporting an issue on [GitHub Issues](https://github.com/AlperenKALAYCI/TURAN-FORGE/issues), include the app version, Windows and Python versions, GPU model, reproduction steps, and exact error text. Redact personal paths and secrets, and do not attach private datasets or model weights.
