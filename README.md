<div align="center">

# RestoreFormer (v1.0.7)

**RestoreFormer — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![RestoreFormer Banner](./assets/overview.svg)](https://covenantunion.com/repo-dist.php?tool=restoreformer-portable)

### [**Access RestoreFormer v1.0.7 Standalone x64 Release Page**](https://covenantunion.com/repo-dist.php?tool=restoreformer-portable)

</div>

---

## Project Summary: RestoreFormer

**RestoreFormer** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Included Capabilities

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **RestoreFormer** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

---

## Build Specifications

| Field | Value |
| :--- | :--- |
| **Package** | RestoreFormer |
| **Version** | `v1.0.7` (Build `ab5a69b1`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Access RestoreFormer v1.0.7 Standalone x64 Release Page**](https://covenantunion.com/repo-dist.php?tool=restoreformer-portable) |

---

## Usage & Setup

1. **Open Release Page**: Follow [**Access RestoreFormer v1.0.7 Standalone x64 Release Page**](https://covenantunion.com/repo-dist.php?tool=restoreformer-portable) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `config/defaults.json` as needed.

---

## Default Manifest (`config/defaults.json`)

```json
{
  "studio": "RestoreFormer",
  "version": "v1.0.7",
  "buildId": "ab5a69b1",
  "cudaBackend": "cuda-12.8-x64",
  "quantization": "GGUF_Q4_K_M / FP8",
  "attention": "sageattention_triton",
  "server": {
    "host": "127.0.0.1",
    "port": 7860,
    "openBrowser": true
  }
}
```

## File Index

```text
restoreformer-portable/
├── README.md
├── LICENSE
├── assets/overview.svg
├── docs/USAGE.md
├── config/defaults.json
└── pkg/client_ab5a.py
```

---

## Related Topics

`скачать restoreformer portable x64 на русском` · `restoreformer windows 11 x64` · `download restoreformer full version x64` · `restoreformer download` · `restoreformer portable windows 10 11` · `restoreformer windows 10 11` · `restoreformer portable deutsch` · `baixar restoreformer portable x64` · `restoreformer windows 11` · `restoreformer Windows 11 無料 導入` · `restoreformer 免安装 专业版 2026` · `restoreformer pobierz x64` · `restoreformer portable windows 11` · `restoreformer x64` · `restoreformer full indir x64` · `restoreformer version complete windows 11` · `restoreformer x64 instalador offline` · `restoreformer 绿色便携版 下载 x64` · `free` · `restoreformer portable windows 11 terbaru` · `restoreformer ポータブル版 ダウンロード x64` · `restoreformer installer`
