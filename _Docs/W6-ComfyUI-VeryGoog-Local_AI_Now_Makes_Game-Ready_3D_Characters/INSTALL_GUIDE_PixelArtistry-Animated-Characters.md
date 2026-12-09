# PixelArtistry Animated Characters — Human & Agent Installation Guide

> **Source:** Distilled from [W6-ComfyUI-VeryGoog-Local_AI_Now_Makes_Game-Ready_3D_Characters.md](./W6-ComfyUI-VeryGoog-Local_AI_Now_Makes_Game-Ready_3D_Characters.md)  
> **Reference Video:** [Local AI Now Makes Game-Ready 3D Characters (Fully Animated!)](https://www.youtube.com/watch?v=bEiW6L7Y7NM)  
> **Target Repository:** [pixelartistry/PixelArtistry-Animated-Characters](https://github.com/pixelartistry/PixelArtistry-Animated-Characters)

![Fig. 1: Video thumbnail for "Local AI Now Makes Game-Ready 3D Characters (Fully Animated!)" showing a stylized 3D character with a cyan skeleton rigging overlay. (page1_img1.png)](./images/page1_img1.png)

---

## 1. Agent Execution Contract & HITL Map

This guide is structured so an **AI agent** can execute all CLI, Git, Python, compilation, and verification steps autonomously, pausing for **Human-in-the-Loop (HITL)** assistance only where GUI installers, UAC elevation, or ComfyUI canvas interactions are required.

### Environment Profile (Tested Target)

| Component | Value |
| :--- | :--- |
| **OS / Shell** | Windows 11 (`cmd.exe` / VS 2022 `x64 Native Tools Command Prompt`) |
| **GPU / Driver** | NVIDIA RTX 5090 (`TORCH_CUDA_ARCH_LIST=12.0`, Blackwell `sm_120`), Driver `610.88` (CUDA UMD `13.3`) |
| **ComfyUI Root** | `C:\W6\_Progs\ComfyUI_windows_portable` |
| **Main Python** | `python_embeded\python.exe` → **Python 3.13.14** + **PyTorch 2.14.1+cu130** |
| **WTiVo Python** | `ComfyUI\custom_nodes\WTiVo-WatertightVoxel-ComfyuiNode\_py312\python.exe` → **Python 3.12.10** + **PyTorch 2.8.0+cu128** |
| **CUDA Compiler** | `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0\bin\nvcc.exe` |
| **Blender** | `C:\W6\_Progs\blender\blender.exe` (Blender 5.2.2 / 5.3.x portable, no extra add-ons) |

### Agent vs. HITL Responsibilities

| Phase | Owner | Action Summary |
| :--- | :--- | :--- |
| **Phase 0** | **Agent + HITL** | Verify environment; **HITL** ensures ComfyUI is closed before modifying packages. |
| **Phase 1** | **Agent** | Clone all 9 custom node packs at pinned commits and install pure-Python dependencies. |
| **Phase 2** | **HITL + Agent** | **HITL** installs CUDA Toolkit `13.0.3` (GUI/UAC) & VS 2022 C++ tools if missing; **Agent** extracts Python `3.13.14` `include/` + `libs/`. |
| **Phase 3** | **Agent** | Compile `cumesh`, `nvdiffrast`, `flex_gemm`, and `o-voxel` against `PyTorch 2.14.1+cu130` (`sm_120`). |
| **Phase 4** | **Agent** | **Featured:** Build the isolated **Python 3.12.10 + PyTorch 2.8.0+cu128** (`_py312`) runtime for **WTiVo** and bind `inprocess.py`. |
| **Phase 5** | **Agent** | Download/place the 13 required models and copy the 2 workflow JSONs. |
| **Phase 6** | **HITL + Agent** | **HITL** launches ComfyUI (`run_nvidia_gpu.bat`), sets input image & `Blender path - set once` (no quotes), and runs the workflow. |

> [!IMPORTANT]
> **Critical Agent Guardrails**
> 1. **Do not downgrade main PyTorch:** Never blindly run `pip install -r requirements.txt` on new custom nodes if it pins an older `torch` or `numpy` and would overwrite `2.14.1+cu130`.
> 2. **GPU Architecture Flag:** Replace `TORCH_CUDA_ARCH_LIST=12.0` (RTX 50-series) with `8.9` (RTX 40-series) or `8.6` (RTX 30-series) if running on older hardware.
> 3. **WTiVo GPU Build:** For RTX 20/30/40 cards, unpack `build\ForNonBlackwellgpu(rtx50 and below).rar` inside the WTiVo node folder; RTX 50-series uses the default prebuilt `build/` files.

---

## 2. Why This Setup Uses Two Python Versions (Featured Architecture)

Workflow repositories like `PixelArtistry-Animated-Characters` target **Python 3.12 + PyTorch 2.8 + CUDA 12** because the **WTiVo** watertight voxel node (`WTiVo-WatertightVoxel-ComfyuiNode`) ships **prebuilt Windows binaries** (`cellocut_gpupr_fast.pyd` and `cppmodules.cp312-win_amd64.pyd`) compiled specifically against **CPython 3.12 (`cp312`)** and **PyTorch 2.8.x**.

* **Main Environment (`python_embeded\python.exe`):** Runs **Python 3.13.14 + PyTorch 2.14.1+cu130**. All pure-Python nodes, `triton-windows`, and locally compiled `ComfyUI-Trellis2` extensions (`cumesh`, `nvdiffrast`, `flex_gemm`, `o_voxel`) run here. WTiVo's prebuilt `cp312` binaries **cannot** load in this environment (`DLL load failed` / ABI mismatch).
* **Isolated WTiVo Environment (`...WTiVo-WatertightVoxel-ComfyuiNode\_py312\python.exe`):** Runs an embeddable **Python 3.12.10 + PyTorch 2.8.0+cu128** installation inside the WTiVo node directory.
  * `torch==2.8.0` from the **`cu128`** index is used because CUDA 12.8 is the first PyTorch 2.8 build with native Blackwell (`sm_120`) kernels for the RTX 5090.
  * WTiVo's `inprocess.py` is patched to spawn `_py312\python.exe` as a subprocess worker instead of `sys.executable`, keeping the rest of ComfyUI on Python 3.13.14 with zero global `PATH` or registry changes.

![Fig. 5: WTiVo-WatertightVoxel-ComfyuiNode installation instructions showing the torch 2.8.0+cu128 verification requirement. (page7_img2.png)](./images/page7_img2.png)

![Fig. 7: WTiVo native build selection instructions distinguishing RTX 50-series GPUs (prebuilt build/ files) from older NVIDIA GPUs. (page8_img2.png)](./images/page8_img2.png)

---

## 3. Phase 0 — Pre-Flight Checks & ComfyUI Shutdown

**Owner:** Agent (checks) + HITL (close ComfyUI if running)

1. **Ensure ComfyUI is closed** before running `pip` commands. If ComfyUI is running, `pip` will fail with `WinError 5: Access is denied` (for example on `PIL\_imaging.cp313-win_amd64.pyd`).
2. **Verify main Python, PyTorch, and GPU driver:**

```bat
cd /d C:\W6\_Progs\ComfyUI_windows_portable
python_embeded\python.exe -c "import sys, torch; print('Python:', sys.version.split()[0], '| PyTorch:', torch.__version__)"
nvidia-smi
dir /b "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA"
```

**Expected Verification:**
* `Python: 3.13.14 | PyTorch: 2.14.1+cu130`
* `nvidia-smi` reports Driver `610.88` (or newer supporting CUDA 13.x).

![Fig. 8: Pip installation error (WinError 5: Access is denied on PIL\_imaging.cp313-win_amd64.pyd) caused by ComfyUI still running and locking files. (page10_img1.png)](./images/page10_img1.png)

---

## 4. Phase 1 — Clone Custom Nodes & Install Pure-Python Packages

**Owner:** Agent

![Fig. 2: GitHub repository page for PixelArtistry-Animated-Characters highlighting the workflows folder and Install-PixelArtistry-Animated-Characters.bat installer. (page3_img1.png)](./images/page3_img1.png)

![Fig. 4: Windows Explorer view of C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes showing the existing ComfyUI-UltraTex folder before cloning additional nodes. (page7_img1.png)](./images/page7_img1.png)

Run the following commands from `C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes` to clone all 9 tested node packs at their pinned commits:

```bat
cd /d C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes

git clone https://github.com/Mstafa-awad/WTiVo-WatertightVoxel-ComfyuiNode
cd WTiVo-WatertightVoxel-ComfyuiNode
git checkout fb9e9ea
cd ..

git clone https://github.com/Mstafa-awad/ComfyUI-Mesh-Quad-Reconstruct
cd ComfyUI-Mesh-Quad-Reconstruct
git checkout 74048b3
..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
cd ..

git clone https://github.com/Mstafa-awad/ComfyUI-Memory-Cleaner
cd ComfyUI-Memory-Cleaner
git checkout 3357282
cd ..

git clone https://github.com/Mstafa-awad/LODTailor-The-Mesh-Trimmer-ComfyuiNode
cd LODTailor-The-Mesh-Trimmer-ComfyuiNode
git checkout 3d25b7d
cd ..

git clone https://github.com/Mstafa-awad/LODTailor-Bake-Forger
cd LODTailor-Bake-Forger
git checkout f13589c
cd ..

git clone https://github.com/Mstafa-awad/WTiVo-FastMergeByDistance
cd WTiVo-FastMergeByDistance
git checkout 5392949
..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
cd ..

if not exist comfyui_ultratex_modular mkdir comfyui_ultratex_modular
cd comfyui_ultratex_modular
git clone https://github.com/Mstafa-awad/UltraTex-ComfyUI-nodes
cd UltraTex-ComfyUI-nodes
git checkout 4dea3ff
..\..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
..\..\..\..\python_embeded\python.exe -m pip install "gguf>=0.13"
cd ..\..

git clone https://github.com/city96/ComfyUI-GGUF
cd ComfyUI-GGUF
git checkout 4dfc025
..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
cd ..

git clone https://github.com/visualbruno/ComfyUI-Trellis2
cd ComfyUI-Trellis2
git checkout 1459741
..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
cd ..
```

Next, install `triton-windows` into the main Python environment (note: `pip install triton` fails on Windows Python 3.13; use `triton-windows`):

```bat
cd /d C:\W6\_Progs\ComfyUI_windows_portable
python_embeded\python.exe -m pip install triton-windows
```

![Fig. 6: Command Prompt output cloning WTiVo-WatertightVoxel-ComfyuiNode and checking out commit fb9e9ea in detached HEAD state. (page8_img1.png)](./images/page8_img1.png)

---

## 5. Phase 2 — Build Toolchain Setup (CUDA 13.0, VS 2022, Python 3.13 Headers)

Because `PyTorch 2.14.1+cu130` requires an exact `major.minor` match (`13.0`) between `nvcc` and PyTorch to compile `ComfyUI-Trellis2`'s C++/CUDA extensions, CUDA Toolkit `v13.0`, Visual Studio 2022 C++ Build Tools, and Python `3.13.14` headers/libs must be present.

### Step 2A: Install CUDA Toolkit 13.0 (HITL Gate if `v13.0` is missing)

**Owner:** HITL (if `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0\bin\nvcc.exe` does not exist)

1. Open the [NVIDIA CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive) and select **CUDA Toolkit 13.0.3** (or any `13.0.x` release) → **Windows** → **x86_64** → **11** (or **10**) → **exe (local)**.
2. Run `cuda_13.0.3_windows.exe` using **Custom (Advanced)** and ensure **CUDA → Development** and **Runtime** are checked (CUDA 13.0 installers do not overwrite your `610.88` display driver; optionally uncheck *Visual Studio Integration*).
3. **Verification:** `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0\bin\nvcc.exe` exists on disk.

![Fig. 16: NVIDIA CUDA Toolkit Archive webpage highlighting CUDA Toolkit 13.0.3 (April 2026) for download. (page16_img1.png)](./images/page16_img1.png)

![Fig. 17: CUDA Toolkit 13.0 Update 3 Downloads page configured for Windows x86_64 11 exe (local) with the 2.3 GB installer download button highlighted. (page17_img1.png)](./images/page17_img1.png)

### Step 2B: Initialize VS 2022 x64 Build Shell & Extract Python 3.13.14 `include/` + `libs/`

**Owner:** Agent

1. Initialize the VS 2022 `x64` environment via `vcvars64.bat`:

```bat
for /f "usebackq tokens=*" %i in (`"%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vswhere.exe" -latest -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath`) do call "%i\VC\Auxiliary\Build\vcvars64.bat"
cd /d C:\W6\_Progs\ComfyUI_windows_portable
```

![Fig. 18: Command Prompt initializing the Visual Studio 2022 Developer Command Prompt (v17.14.4) x64 build environment via vcvars64.bat. (page18_img1.png)](./images/page18_img1.png)

2. Check for `python_embeded\include\Python.h`. If missing, extract **only** `include` and `libs` from CPython's official `3.13.14` NuGet package into `python_embeded`:

```bat
if exist python_embeded\include\Python.h (echo HEADERS PRESENT) else (
    mkdir _pydev
    curl.exe -L "https://www.nuget.org/api/v2/package/python/3.13.14" -o _pydev\py313.zip
    tar -xf _pydev\py313.zip -C _pydev tools/include tools/libs
    xcopy /E /I /Y _pydev\tools\include python_embeded\include
    xcopy /E /I /Y _pydev\tools\libs python_embeded\libs
    rmdir /s /q _pydev
)
```

**Expected Verification:** `python_embeded\include\Python.h` and `python_embeded\libs\python313.lib` exist on disk.

![Fig. 19: Command Prompt check for python_embeded\include\Python.h printing MISSING HEADERS. (page18_img2.png)](./images/page18_img2.png)

![Fig. 20: Directory check confirming Python.h (in python_embeded\include) and python313.lib (in python_embeded\libs) are present after extraction. (page19_img1.png)](./images/page19_img1.png)

---

## 6. Phase 3 — Compile `ComfyUI-Trellis2` C++/CUDA Extensions

**Owner:** Agent (in the same `vcvars64`-initialized `cmd.exe` session)

Set the CUDA 13.0 and Blackwell (`12.0`) build environment variables:

```bat
cd /d C:\W6\_Progs\ComfyUI_windows_portable
set "CUDA_HOME=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0"
set "CUDA_PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0"
set "PATH=%CUDA_PATH%\bin;%PATH%"
set TORCH_CUDA_ARCH_LIST=12.0
set DISTUTILS_USE_SDK=1
set MAX_JOBS=8
```

### 3.1 Build `cumesh` (with Eigen 3.4.0 + `MathFunctions.h` patch)

```bat
git clone --recursive https://github.com/visualbruno/CuMesh.git _b_cumesh
git -C _b_cumesh submodule update --init --recursive
if exist _b_cumesh\third_party\cubvh\third_party\eigen rmdir /s /q _b_cumesh\third_party\cubvh\third_party\eigen
git clone --depth 1 --branch 3.4.0 https://gitlab.com/libeigen/eigen.git _b_cumesh\third_party\cubvh\third_party\eigen
python_embeded\python.exe -c "p=r'_b_cumesh\third_party\cubvh\third_party\eigen\Eigen\src\Core\MathFunctions.h'; s=open(p,encoding='utf-8').read(); assert 'EIGEN_USING_STD(arg)' in s; open(p,'w',encoding='utf-8').write(s.replace('EIGEN_USING_STD(arg)','using std::arg;'))"
python_embeded\python.exe -m pip install ./_b_cumesh --no-build-isolation --no-cache-dir
python_embeded\python.exe -c "import torch, cumesh; print(cumesh.__file__)"
rmdir /s /q _b_cumesh
```

### 3.2 Build `nvdiffrast`

```bat
git clone --recursive https://github.com/NVlabs/nvdiffrast.git _b_nvdiff
python_embeded\python.exe -m pip install ./_b_nvdiff --no-build-isolation --no-cache-dir
python_embeded\python.exe -c "import torch, nvdiffrast.torch as dr; print(dr.__file__)"
rmdir /s /q _b_nvdiff
```

### 3.3 Build `flex_gemm` (using `erickstryck/FlexGEMM` + `/std:c++20`)

```bat
git clone --recursive https://github.com/erickstryck/FlexGEMM.git _b_flex
python_embeded\python.exe -c "import re; p=r'_b_flex\setup.py'; s=open(p,encoding='utf-8').read(); s=re.sub(r'c\+\+1[47]','c++20',s); open(p,'w',encoding='utf-8').write(s)"
set "CL=/std:c++20"
set MAX_JOBS=1
python_embeded\python.exe -m pip install ./_b_flex --no-build-isolation --no-cache-dir -v 2>&1 | findstr /I /C:"FAILED:" /C:"error C" /C:"error:" /C:"fatal error" /C:"Successfully installed"
rmdir /s /q _b_flex
```

### 3.4 Build `o_voxel` (with Eigen 3.4.0 + `MathFunctions.h` patch + `/std:c++20`)

```bat
if exist _b_t2 rmdir /s /q _b_t2
git clone --depth 1 https://github.com/visualbruno/TRELLIS.2.git _b_t2
if exist _b_t2\o-voxel\third_party\eigen rmdir /s /q _b_t2\o-voxel\third_party\eigen
git clone --depth 1 --branch 3.4.0 https://gitlab.com/libeigen/eigen.git _b_t2\o-voxel\third_party\eigen
python_embeded\python.exe -c "p=r'_b_t2\o-voxel\third_party\eigen\Eigen\src\Core\MathFunctions.h'; s=open(p,encoding='utf-8').read(); assert 'EIGEN_USING_STD(arg)' in s; open(p,'w',encoding='utf-8').write(s.replace('EIGEN_USING_STD(arg)','using std::arg;')); print('EIGEN PATCHED')"
set "CL=/std:c++20"
set MAX_JOBS=8
python_embeded\python.exe -m pip install ./_b_t2/o-voxel --no-build-isolation --no-cache-dir
rmdir /s /q _b_t2
```

### 3.5 Verify All 5 Trellis2 Modules in Main Python

```bat
python_embeded\python.exe -c "import triton, cumesh, flex_gemm, nvdiffrast.torch, o_voxel; from o_voxel.convert import tiled_flexible_dual_grid_to_mesh; print('ALL 5 READY')"
```

**Expected Verification:** Terminal prints `ALL 5 READY`.

---

## 7. Phase 4 — Install Dedicated Python 3.12.10 (`_py312`) for WTiVo (Featured)

**Owner:** Agent

Because WTiVo's prebuilt `.pyd` extensions (`cellocut_gpupr_fast.pyd` and `cppmodules.cp312-win_amd64.pyd`) require **Python 3.12 + PyTorch 2.8.x**, install an isolated embeddable Python 3.12.10 runtime directly inside the WTiVo node folder and bind `inprocess.py` to it.

### Step 4.1: Create `_py312` with Python 3.12.10, `pip`, `numpy`, and `trimesh`

```bat
cd /d C:\W6\_Progs\ComfyUI_windows_portable
set "WTIVO_DIR=ComfyUI\custom_nodes\WTiVo-WatertightVoxel-ComfyuiNode"
mkdir "%WTIVO_DIR%\_py312"
curl.exe -L "https://www.python.org/ftp/python/3.12.10/python-3.12.10-embed-amd64.zip" -o "%WTIVO_DIR%\_py312\py312.zip"
tar -xf "%WTIVO_DIR%\_py312\py312.zip" -C "%WTIVO_DIR%\_py312"
del "%WTIVO_DIR%\_py312\py312.zip"
python_embeded\python.exe -c "p=r'%WTIVO_DIR%\_py312\python312._pth'; s=open(p,encoding='utf-8').read().replace('#import site','import site'); open(p,'w',encoding='utf-8').write(s)"
curl.exe -L "https://bootstrap.pypa.io/get-pip.py" -o "%WTIVO_DIR%\_py312\get-pip.py"
"%WTIVO_DIR%\_py312\python.exe" "%WTIVO_DIR%\_py312\get-pip.py"
del "%WTIVO_DIR%\_py312\get-pip.py"
"%WTIVO_DIR%\_py312\python.exe" -m pip install numpy trimesh
```

### Step 4.2: Install `torch==2.8.0+cu128` into `_py312`

```bat
"%WTIVO_DIR%\_py312\python.exe" -m pip install --force-reinstall "torch==2.8.0" --index-url https://download.pytorch.org/whl/cu128
```

**Expected Verification:** `pip` completes with `Successfully installed torch-2.8.0+cu128`.

### Step 4.3: Verify WTiVo's `cp312` Binaries Load Cleanly

```bat
"%WTIVO_DIR%\_py312\python.exe" -c "import sys, os, torch; b=os.path.abspath(r'%WTIVO_DIR%\build'); os.add_dll_directory(b); sys.path.insert(0, b); import cppmodules, cellocut_gpupr_fast, cellocut_vdb_watertight; print('WTIVO CP312 BACKEND OK')"
```

**Expected Verification:** Terminal prints `WTIVO CP312 BACKEND OK`.

### Step 4.4: Patch `inprocess.py` to Route WTiVo Subprocesses to `_py312\python.exe`

```bat
python_embeded\python.exe -c "p=r'%WTIVO_DIR%\inprocess.py'; s=open(p,encoding='utf-8').read(); old='        cmd = [\n            sys.executable, wtivo_script,'; new='        _py312 = os.path.join(os.path.dirname(os.path.abspath(__file__)), \"_py312\", \"python.exe\")\n        _worker_py = _py312 if os.path.exists(_py312) else sys.executable\n        cmd = [\n            _worker_py, wtivo_script,'; open(p,'w',encoding='utf-8').write(s.replace(old, new)) if old in s else None; assert '_py312' in open(p,encoding='utf-8').read(); print('INPROCESS READY')"
```

**Expected Verification:** Terminal prints `INPROCESS READY`.

---

## 8. Phase 5 — Download Models & Install Workflows

**Owner:** Agent

### 5.1 Models (~26 GB + UltraTex scratch space)

Download each model into its corresponding subfolder under `ComfyUI\models\`:

| File | Target Folder (`ComfyUI\models\...`) | Source |
| :--- | :--- | :--- |
| `pixal3d_int8_convrot.safetensors` | `diffusion_models` | [Comfy-Org/Pixal3D](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/diffusion_models/pixal3d_int8_convrot.safetensors) |
| `trellis_2_int8_convrot.safetensors` | `diffusion_models` | [Comfy-Org/TRELLIS.2](https://huggingface.co/Comfy-Org/TRELLIS.2/resolve/main/diffusion_models/trellis_2_int8_convrot.safetensors) |
| `trellis_2_shape_vae_bf16.safetensors` | `vae` | [Comfy-Org/Pixal3D](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/vae/trellis_2_shape_vae_bf16.safetensors) |
| `trellis_2_texture_vae_bf16.safetensors` | `vae` | [Comfy-Org/Pixal3D](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/vae/trellis_2_texture_vae_bf16.safetensors) |
| `dino_v3_L_naf_fp32.safetensors` | `clip_vision` | [Comfy-Org/Pixal3D](https://huggingface.co/Comfy-Org/Pixal3D/resolve/main/clip_vision/dino_v3_L_naf_fp32.safetensors) |
| `moge_2_vitl_normal_fp16.safetensors` | `geometry_estimation` | [Comfy-Org/MoGe](https://huggingface.co/Comfy-Org/MoGe/resolve/main/geometry_estimation/moge_2_vitl_normal_fp16.safetensors) |
| `birefnet.safetensors` | `background_removal` | [Comfy-Org/BiRefNet](https://huggingface.co/Comfy-Org/BiRefNet/resolve/main/background_removal/birefnet.safetensors) |
| `flux-2-klein-base-9b-Q4_0.gguf` | `diffusion_models` (or `unet`) | [unsloth/FLUX.2-klein-base-9B-GGUF](https://huggingface.co/unsloth/FLUX.2-klein-base-9B-GGUF/resolve/main/flux-2-klein-base-9b-Q4_0.gguf) |
| `Qwen3-8B-Q4_K_M.gguf` | `text_encoders` | [unsloth/Qwen3-8B-GGUF](https://huggingface.co/unsloth/Qwen3-8B-GGUF/resolve/main/Qwen3-8B-Q4_K_M.gguf) |
| `flux2-vae.safetensors` | `vae` | [Comfy-Org/flux2-dev](https://huggingface.co/Comfy-Org/flux2-dev/resolve/main/split_files/vae/flux2-vae.safetensors) |
| `ultratex_flux2.safetensors` | `loras` | [ModelScope Yibo-Zhang/UltraTex](https://www.modelscope.ai/models/Yibo-Zhang/UltraTex): `flux2/lora/dit_lora.safetensors` → **rename** |
| `ultratex_flux2_mr.safetensors` | `loras` | ModelScope Yibo-Zhang/UltraTex: `flux2_mr/lora/dit_lora.safetensors` → **rename** |
| `ultratex_flux2_decoder.pt` | `ultratex` (create folder) | ModelScope Yibo-Zhang/UltraTex: `flux2/decoder.pt` → **rename** |

> [!WARNING]
> Both UltraTex LoRAs are named `dit_lora.safetensors` on ModelScope. Rename each immediately after downloading so the second does not overwrite the first.

### 5.2 Workflows

Copy `PixelArtistry_05_Image_to_LowPoly_Character_UltraTex.json` and `PixelArtistry_05p_Image_to_LowPoly_Prop_UltraTex.json` from [PixelArtistry-Animated-Characters/workflows](https://github.com/pixelartistry/PixelArtistry-Animated-Characters/tree/main/workflows) into:

```text
C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\user\default\workflows\PixelArtistry
```

![Fig. 3: GitHub workflows directory listing PixelArtistry_05_Image_to_LowPoly_Character_UltraTex.json and PixelArtistry_05p_Image_to_LowPoly_Prop_UltraTex.json. (page3_img2.png)](./images/page3_img2.png)

![Fig. 26: GitHub workflows directory highlighting PixelArtistry_05_Image_to_LowPoly_Character_UltraTex.json and PixelArtistry_05p_Image_to_LowPoly_Prop_UltraTex.json for copying into ComfyUI. (page23_img1.png)](./images/page23_img1.png)

---

## 9. Phase 6 — Blender Verification, Launch & Canvas Configuration

**Owner:** Agent (Blender check) + HITL (ComfyUI launch & canvas setup)

### Step 6.1: Verify Blender Path & Compatibility

Run in `cmd.exe` to locate `blender.exe` and confirm it uses modern Blender 5.x APIs (no output from `findstr` is expected):

```bat
cd /d C:\W6\_Progs\ComfyUI_windows_portable
dir /s /b C:\W6\blender.exe "C:\Program Files\Blender Foundation\blender.exe" 2>nul
C:\W6\_Progs\blender\blender.exe --version && findstr /S /N /I "import_scene.obj export_scene.obj use_auto_smooth" ComfyUI\custom_nodes\LODTailor-*
```

*(If Blender is not installed yet, **HITL** extracts a clean portable Blender 4.2+ LTS / 5.x build into `C:\W6\_Progs\blender\`.)*

### Step 6.2: Launch ComfyUI & Configure the Workflow (HITL)

1. Double-click `run_nvidia_gpu.bat` in `C:\W6\_Progs\ComfyUI_windows_portable`. *(Note: If custom nodes throw errors on first drop, restart ComfyUI once or twice so all node schemas settle.)*
2. Open `PixelArtistry_05_Image_to_LowPoly_Character_UltraTex.json` from the Workflows sidebar.
3. In **"Upload Input Image Here"**, load your front-view T-pose character image (e.g., `01_front_00002.png`, `1024x1024`).
4. In **"Blender path - set once"** (bottom-left of `1 Watertight High-Poly`), enter `C:\W6\_Progs\blender\blender.exe` **without surrounding quotation marks**.
5. Click **Run**. Node 327 (`3 - WTiVo (make watertight)`) executes via `_py312\python.exe` and passes the watertight mesh to `4 - LODTailor` and `8 - Bake Forger`.

![Fig. 9: Windows Explorer view of C:\W6\_Progs\ComfyUI_windows_portable highlighting run_nvidia_gpu.bat to launch ComfyUI. (page11_img1.png)](./images/page11_img1.png)

![Fig. 27: Full overview of the PixelArtistry Image-to-LowPoly Character UltraTex workflow graph on the ComfyUI canvas. (page24_img1.png)](./images/page24_img1.png)

![Fig. 28: ComfyUI Load Image node ("Upload Input Image Here") loaded with the front-view T-pose character image 01_front_00002.png (1024x1024). (page25_img1.png)](./images/page25_img1.png)

![Fig. 29: ComfyUI "Blender path - set once" STRING node being edited with the Blender executable path inside quotes, alongside the VRAM settings table. (page26_img1.png)](./images/page26_img1.png)

---

## 10. Visual Verification & Common Troubleshooting

### Expected Healthy Execution

After `_py312` is configured, `3 - WTiVo (make watertight)` turns green and outputs a verified watertight mesh to `LODTailor`:

![Fig. 30: ComfyUI node graph showing 3 - WTiVo (make watertight) executing successfully in green, with the quoted Blender path STRING node on the bottom left. (page31_img1.png)](./images/page31_img1.png)

### Troubleshooting: `FileNotFoundError: [WinError 2]` on `4 - LODTailor`

If `LODTailorTheMeshTrimmer` (Node 328) fails with `FileNotFoundError: [WinError 2]`, verify that `blender.exe` exists at the exact path and **remove any surrounding quotation marks** from the `"Blender path - set once"` STRING node (`C:\W6\_Progs\blender\blender.exe`, not `"C:\W6\_Progs\blender\blender.exe"`).

![Fig. 31: ComfyUI workflow failure on Node 328 (4 - LODTailor - lighter + stays watertight) reporting FileNotFoundError: [WinError 2] The system cannot find the file specified. (page32_img1.png)](./images/page32_img1.png)

![Fig. 32: Close-up of the ComfyUI "Blender path - set once" STRING node highlighting the surrounding quotation marks around "C:\W6\_Progs\blender\blender.exe" to remove. (page33_img1.png)](./images/page33_img1.png)
