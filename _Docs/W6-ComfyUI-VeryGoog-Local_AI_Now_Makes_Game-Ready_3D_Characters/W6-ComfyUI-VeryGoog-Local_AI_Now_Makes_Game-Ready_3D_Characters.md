[Local AI Now Makes Game-Ready 3D Characters (Fully Animated!)](https://www.youtube.com/watch?v=bEiW6L7Y7NM)
[https://www.youtube.com/watch?v=bEiW6L7Y7NM](https://www.youtube.com/watch?v=bEiW6L7Y7NM)

*Fig. 1: Video thumbnail for "Local AI Now Makes Game-Ready 3D Characters (Fully Animated!)" showing a stylized 3D character with a cyan skeleton rigging overlay. (page1_img1.png)*

![Fig. 1: Video thumbnail for "Local AI Now Makes Game-Ready 3D Characters (Fully Animated!)" showing a stylized 3D character with a cyan skeleton rigging overlay. (page1_img1.png)](./images/page1_img1.png)

Yes, auto-rigging in [ActionForge](https://actionforge.app/) is completely free, and the resulting rigs and animations are allowed for commercial use.

Because [ActionForge](https://actionforge.app/) processes everything locally in your browser (or via its free Windows/Linux desktop app) without uploading your files to a server, you retain full rights to your own models and exported rigs. [[1](https://www.youtube.com/watch?v=i4lCE-_Uem0), [2](https://actionforge.app/help/main-page.html), [3](https://gamefromscratch.com/actionforge-super-powered-mixamo-alternative/)]

### Licensing & Ownership Breakdown

* **Your Custom Characters & Rigs.** Everything runs client-side on your machine, and the [ActionForge Documentation](https://actionforge.app/help/main-page.html) confirms nothing you make is uploaded or claimed by the platform. You can export your rigged characters in `.fbx` or `.glb` format for Unreal Engine, Unity, Godot, or Blender and use them in commercial projects. [[1](https://actionforge.app/), [2](https://actionforge.app/help/main-page.html), [3](https://gamefromscratch.com/actionforge-super-powered-mixamo-alternative/)]
* **Library Animations.** The built-in animation library is licensed under **CC0 (Public Domain)**, meaning you can apply those animations to your rigged characters and ship them in commercial games or videos with no royalties or attribution required. [[1](https://www.reddit.com/r/godot/comments/1w38ast/got_tired_of_not_being_able_to_edit_mixamo/), [2](https://actionforge.app/help/main-page.html)]
* **Source Code.** While the tool and its outputs are free to use commercially, the underlying application code itself is proprietary (`Code ©`), meaning you cannot redistribute or resell the ActionForge software itself. [[1](https://actionforge.app/help/main-page.html)]

*(Note: A different tool with a similar name—Action Forge for After Effects—had a free non-commercial tier, which occasionally causes confusion, whereas the browser-based 3D rigging tool at `actionforge.app` is free for commercial work.)* [[1](https://www.instagram.com/amirwarriorfx/reel/Db-EW9wMpYI/?hl=fr), [2](https://www.youtube.com/watch?v=i4lCE-_Uem0), [3](https://actionforge.app/help/main-page.html), [4](https://www.reddit.com/r/godot/comments/1w38ast/got_tired_of_not_being_able_to_edit_mixamo/)]

If you are planning to export your rigged character to a specific engine, let me know which **target software** (Unreal Engine 5, Unity, Godot, or Blender) you use, and I can share the best export settings and skeleton presets for it.

---

For **watertight** nodes (used in 3D workflows to repair open or non-manifold meshes for 3D printing or game engines), [ComfyUI](https://github.com/comfy-org/comfyui) offers a few dedicated custom nodes to remesh and validate 3D models: [[1](https://comfy.icu/node/AntonioilevRemeshGPU), [2](https://github.com/Mstafa-awad/WTiVo-WatertightVoxel-ComfyuiNode), [3](https://comfy.icu/node/mesh_uv_watertight)]

1. **WTiVo (Watertight Voxel Remeshing)**
   * **Purpose.** Converts defective, open, or non-manifold 3D triangle meshes—such as raw outputs from AI 3D generators like TRELLIS—into closed, manifold meshes.
   * **How it works.** Uses sparse voxel fields, tetrahedral cell cuts, CUDA graph optimization, and manifold contouring directly in-process.
   * **Where to get it.** Available on GitHub via the `WTiVo-WatertightVoxel-ComfyuiNode` repository. [[1](https://github.com/Mstafa-awad/WTiVo-WatertightVoxel-ComfyuiNode)]

2. **GPU Mesh Builder (Watertight)**
   * **Purpose.** Rebuilds and remeshes 3D geometry on the GPU to ensure a closed, watertight surface.
   * **Installation & Setup.** Included in the [ComfyUI Antonioilev Lightpack](https://www.runcomfy.com/comfyui-nodes/ComfyUI_Antonioilev), which can also be searched as "Antonioilev Light Pack" in ComfyUI Manager.
   * **Caveat.** This pack does not auto-install dependencies; you must manually run `pip install cumesh` alongside a working CUDA PyTorch build, otherwise the node will silently fail to appear in your menu. [[1](https://comfy.icu/node/AntonioilevRemeshGPU)]

3. **Mesh UV Watertight**
   * **Purpose.** Acts as an inline diagnostic and pass-through node rather than a repair tool.
   * **How it works.** You slot it at the end of a 3D repair chain to inspect a `TRIMESH` object. Because it functions as an output node, it executes on every queue and prints vertex/face counts along with a `watertight=True/False` status directly to your console. More details are listed on the [ComfyUI Cloud Mesh UV Watertight page](https://comfy.icu/node/mesh_uv_watertight). [[1](https://comfy.icu/node/mesh_uv_watertight)]

*(Note: If you meant a specific custom node pack literally named **"Watertide"** for water simulations or shaders rather than 3D mesh repair, let me know so I can look into that specific pack!)*

If you're working on a 3D pipeline, tell me:

* Which **3D generator model** you are using (e.g., TRELLIS, Hunyuan3D, TripoSR)
* Your **target output** (3D printing, game assets, rendering)
* Any **errors** you're running into during installation

I can recommend the best node setup and settings for your workflow.

---

[https://github.com/pixelartistry/PixelArtistry-Animated-Characters](https://github.com/pixelartistry/PixelArtistry-Animated-Characters)

*Fig. 2: GitHub repository page for `PixelArtistry-Animated-Characters` highlighting the `workflows` folder and `Install-PixelArtistry-Animated-Characters.bat` installer. (page3_img1.png)*

![Fig. 2: GitHub repository page for PixelArtistry-Animated-Characters highlighting the workflows folder and Install-PixelArtistry-Animated-Characters.bat installer. (page3_img1.png)](./images/page3_img1.png)

[https://github.com/pixelartistry/PixelArtistry-Animated-Characters/tree/main/workflows](https://github.com/pixelartistry/PixelArtistry-Animated-Characters/tree/main/workflows)

*Fig. 3: GitHub `workflows` directory listing `PixelArtistry_05_Image_to_LowPoly_Character_UltraTex.json` and `PixelArtistry_05p_Image_to_LowPoly_Prop_UltraTex.json`. (page3_img2.png)*

![Fig. 3: GitHub workflows directory listing PixelArtistry_05_Image_to_LowPoly_Character_UltraTex.json and PixelArtistry_05p_Image_to_LowPoly_Prop_UltraTex.json. (page3_img2.png)](./images/page3_img2.png)

---

# Requirements

* Windows, NVIDIA GPU (tested on an RTX 5080, 16 GB VRAM)
* [ComfyUI-Easy-Install](https://github.com/Tavris1/ComfyUI-Easy-Install) or ComfyUI **Portable** with Python **3.12** + PyTorch **2.8** + CUDA **12** (tested: **ComfyUI 0.39.2**, torch **2.8.0+cu128**)
* [Blender](https://www.blender.org/) for **LODTailor** and **Bake Forger** – a clean portable install **without add-ons** works best (tested: **5.2.2**)
* About **26 GB** of disk for the models (Pixal3D and TRELLIS.2 both included), plus a few GB free for UltraTex's scratch folder (see Settings)

The **watertight** node (**WTiVo**) ships **prebuilt for** Python **3.12** + PyTorch **2.8** + CUDA **12**, so **other** PyTorch versions will **not** run it. Details: [docs/COMPATIBILITY.md](https://github.com/pixelartistry/PixelArtistry-Animated-Characters/blob/main/docs/COMPATIBILITY.md).

# Install

## a) Recommended: the installer

1. On this page: Code → Download ZIP.
2. Unzip it into `ComfyUI-Easy-Install\Add-Ons\` (or next to `python_embeded` in a portable install).
3. Close ComfyUI.
4. Double-click `Install-PixelArtistry-Animated-Characters.bat`.

What it does:

| Step | Action |
| --- | --- |
| 1 | Finds your install, checks that ComfyUI is closed, its version, and Python / PyTorch / CUDA (asks before continuing if they're not 3.12 / 2.8 / 12.x) |
| 2 | Runs the [PixelArtistry Watertight-Meshes installer](https://github.com/pixelartistry/PixelArtistry-Watertight-Meshes): MostAadTech's 3D nodes and the Pixal3D / TRELLIS.2 models (asks before downloading) |
| 3 | Installs MostAadTech's UltraTex low-VRAM nodes and ComfyUI-GGUF, pinned to the tested versions |
| 4 | Installs the Python packages, then loads every compiled part once (WTiVo, CuMesh, Triton …) to prove it runs on your setup |
| 5 | Checks the UltraTex models the way ComfyUI does (linked folders and `extra_model_paths.yaml` count) and asks before downloading the missing ones – no Hugging Face token needed |
| 6 | Finds Blender (or asks for the path) |
| 7 | Puts both workflows into the PixelArtistry folder of the workflow sidebar, with your Blender path filled in |

Safe to run again: existing files are kept, downloads resume, and an existing workflow is backed up as `.bak` before it is replaced. To try the newest node versions instead of the tested ones: open `cmd`, run `set PA_LATEST=1`, and start the installer from that window.

## b) Manual install

1. **Nodes** – clone into `ComfyUI\custom_nodes` and check out the tested commit:

| Node pack | Commit |
| --- | --- |
| [Mstafa-awad/WTiVo-WatertightVoxel-ComfyuiNode](https://github.com/Mstafa-awad/WTiVo-WatertightVoxel-ComfyuiNode) | `fb9e9ea` |
| [Mstafa-awad/ComfyUI-Mesh-Quad-Reconstruct](https://github.com/Mstafa-awad/ComfyUI-Mesh-Quad-Reconstruct) | `74048b3` |
| [Mstafa-awad/ComfyUI-Memory-Cleaner](https://github.com/Mstafa-awad/ComfyUI-Memory-Cleaner) | `3357282` |
| [Mstafa-awad/LODTailor-The-Mesh-Trimmer-ComfyuiNode](https://github.com/Mstafa-awad/LODTailor-The-Mesh-Trimmer-ComfyuiNode) | `3d25b7d` |
| [Mstafa-awad/LODTailor-Bake-Forger](https://github.com/Mstafa-awad/LODTailor-Bake-Forger) | `f13589c` |
| [Mstafa-awad/WTiVo-FastMergeByDistance](https://github.com/Mstafa-awad/WTiVo-FastMergeByDistance) | `5392949` |
| [Mstafa-awad/UltraTex-ComfyUI-nodes](https://github.com/Mstafa-awad/UltraTex-ComfyUI-nodes) → folder `comfyui_ultratex_modular` | `4dea3ff` (2.2.0rc2) |
| [city96/ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF) | `4dfc025` |
| [visualbruno/ComfyUI-Trellis2](https://github.com/visualbruno/ComfyUI-Trellis2) – provides the CuMesh wheels for Quad Reconstruct | `1459741` |

Then install each pack's `requirements.txt` with `python_embeded\python.exe -m pip install -r` …, plus `gguf>=0.13` for the UltraTex nodes. **WTiVo on an RTX 20/30/40 card needs its multi-GPU build: unpack `build\ForNonBlackwellgpu(rtx50 and below).rar`** into the node folder (the Watertight-Meshes installer does this for you).

2. **Models**

| File | Folder | Source |
| --- | --- | --- |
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
| `ultratex_flux2.safetensors` | `loras` | [ModelScope Yibo-Zhang/UltraTex](https://www.modelscope.ai/models/Yibo-Zhang/UltraTex): `flux2/lora/dit_lora.safetensors` → rename |
| `ultratex_flux2_mr.safetensors` | `loras` | ModelScope Yibo-Zhang/UltraTex: `flux2_mr/lora/dit_lora.safetensors` → rename |
| `ultratex_flux2_decoder.pt` | `ultratex` (create it) | ModelScope Yibo-Zhang/UltraTex: `flux2/decoder.pt` → rename |

Both LoRAs are called `dit_lora.safetensors` on ModelScope – rename each one right after downloading, or the second overwrites the first.

3. **Workflows** – copy the two JSONs from `workflows` into `ComfyUI\user\default\workflows\PixelArtistry`, and set the Blender path node once (use forward slashes, e.g. `D:/Blender/blender.exe`).

---

## My Install

cmd in **[BEGIN ADDED]** `C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes` (`cd /d C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes`) **[END ADDED]**

*Fig. 4: Windows Explorer view of `C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes` showing the existing `ComfyUI-UltraTex` folder before cloning additional nodes. (page7_img1.png)*

![Fig. 4: Windows Explorer view of C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes showing the existing ComfyUI-UltraTex folder before cloning additional nodes. (page7_img1.png)](./images/page7_img1.png)

[https://github.com/Mstafa-awad/WTiVo-WatertightVoxel-ComfyuiNode](https://github.com/Mstafa-awad/WTiVo-WatertightVoxel-ComfyuiNode)

*Fig. 5: `WTiVo-WatertightVoxel-ComfyuiNode` installation instructions showing the `torch 2.8.0+cu128` verification requirement. (page7_img2.png)*

![Fig. 5: WTiVo-WatertightVoxel-ComfyuiNode installation instructions showing the torch 2.8.0+cu128 verification requirement. (page7_img2.png)](./images/page7_img2.png)

```bat
git clone https://github.com/Mstafa-awad/WTiVo-WatertightVoxel-ComfyuiNode
cd WTiVo-WatertightVoxel-ComfyuiNode
git checkout fb9e9ea
```

**[BEGIN ADDED]**
Return to `custom_nodes` before cloning the next node:
```bat
cd ..
```
**[END ADDED]**

*Fig. 6: Command Prompt output cloning `WTiVo-WatertightVoxel-ComfyuiNode` and checking out commit `fb9e9ea` in detached HEAD state. (page8_img1.png)*

![Fig. 6: Command Prompt output cloning WTiVo-WatertightVoxel-ComfyuiNode and checking out commit fb9e9ea in detached HEAD state. (page8_img1.png)](./images/page8_img1.png)

*Fig. 7: WTiVo native build selection instructions distinguishing RTX 50-series GPUs (prebuilt `build/` files) from older NVIDIA GPUs. (page8_img2.png)*

![Fig. 7: WTiVo native build selection instructions distinguishing RTX 50-series GPUs (prebuilt build/ files) from older NVIDIA GPUs. (page8_img2.png)](./images/page8_img2.png)

```bat
git clone https://github.com/Mstafa-awad/ComfyUI-Mesh-Quad-Reconstruct
cd ComfyUI-Mesh-Quad-Reconstruct
git checkout 74048b3
..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
```
**[BEGIN ADDED]**
```bat
cd ..
```
**[END ADDED]**
```bat
git clone https://github.com/Mstafa-awad/ComfyUI-Memory-Cleaner
cd ComfyUI-Memory-Cleaner
git checkout 3357282
```
**[BEGIN ADDED]**
```bat
cd ..
```
**[END ADDED]**
```bat
git clone https://github.com/Mstafa-awad/LODTailor-The-Mesh-Trimmer-ComfyuiNode
cd LODTailor-The-Mesh-Trimmer-ComfyuiNode
git checkout 3d25b7d
```
**[BEGIN ADDED]**
```bat
cd ..
```
**[END ADDED]**
```bat
git clone https://github.com/Mstafa-awad/LODTailor-Bake-Forger
cd LODTailor-Bake-Forger
git checkout f13589c
```
**[BEGIN ADDED]**
```bat
cd ..
```
**[END ADDED]**
```bat
git clone https://github.com/Mstafa-awad/WTiVo-FastMergeByDistance
cd WTiVo-FastMergeByDistance
git checkout 5392949
..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
```
**[BEGIN ADDED]**
```bat
cd ..
```
**[END ADDED]**

[Mstafa-awad/UltraTex-ComfyUI-nodes](https://github.com/Mstafa-awad/UltraTex-ComfyUI-nodes) → folder `comfyui_ultratex_modular` / `4dea3ff` (2.2.0rc2)

**[BEGIN ADDED]**
Create `comfyui_ultratex_modular` first if it does not exist, and install `gguf>=0.13`:
```bat
mkdir comfyui_ultratex_modular
```
**[END ADDED]**
```bat
cd comfyui_ultratex_modular
git clone https://github.com/Mstafa-awad/UltraTex-ComfyUI-nodes
cd UltraTex-ComfyUI-nodes
git checkout 4dea3ff
..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
```
**[BEGIN ADDED]**
```bat
..\..\..\..\python_embeded\python.exe -m pip install "gguf>=0.13"
cd ..\..
```
**[END ADDED]**

```bat
git clone https://github.com/city96/ComfyUI-GGUF
cd ComfyUI-GGUF
git checkout 4dfc025
..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
```
**[BEGIN ADDED]**
```bat
cd ..
```
**[END ADDED]**

[visualbruno/ComfyUI-Trellis2](https://github.com/visualbruno/ComfyUI-Trellis2) – provides the CuMesh wheels for Quad Reconstruct

```bat
git clone https://github.com/visualbruno/ComfyUI-Trellis2
cd ComfyUI-Trellis2
git checkout 1459741
..\..\..\python_embeded\python.exe -m pip install -r requirements.txt
```

If the following problem occurs: close running ComfyUI.

**[BEGIN ADDED]**
Then re-run `..\..\..\python_embeded\python.exe -m pip install -r requirements.txt` inside `ComfyUI-Trellis2`, and start ComfyUI via `run_nvidia_gpu.bat`.
**[END ADDED]**

*Fig. 8: Pip installation error (`WinError 5: Access is denied` on `PIL\_imaging.cp313-win_amd64.pyd`) caused by ComfyUI still running and locking files. (page10_img1.png)*

![Fig. 8: Pip installation error (WinError 5: Access is denied on PIL\_imaging.cp313-win_amd64.pyd) caused by ComfyUI still running and locking files. (page10_img1.png)](./images/page10_img1.png)

*Fig. 9: Windows Explorer view of `C:\W6\_Progs\ComfyUI_windows_portable` highlighting `run_nvidia_gpu.bat` to launch ComfyUI. (page11_img1.png)*

![Fig. 9: Windows Explorer view of C:\W6\_Progs\ComfyUI_windows_portable highlighting run_nvidia_gpu.bat to launch ComfyUI. (page11_img1.png)](./images/page11_img1.png)

*Fig. 10: ComfyUI startup console log showing `ComfyUI-Trellis2` failing to import with `ModuleNotFoundError: No module named 'triton'`. (page11_img2.png)*

![Fig. 10: ComfyUI startup console log showing ComfyUI-Trellis2 failing to import with ModuleNotFoundError: No module named 'triton'. (page11_img2.png)](./images/page11_img2.png)

<!-- BEGIN: DEAD_END_NOT_NEEDED (pip install triton fails on Windows Python 3.13; use triton-windows instead) -->

```bat
..\..\..\python_embeded\python.exe -m pip install triton
```

*Fig. 11: Command Prompt error when running `pip install triton` directly on Windows Python 3.13 (no matching distribution found). (page11_img3.png)*

![Fig. 11: Command Prompt error when running pip install triton directly on Windows Python 3.13 (no matching distribution found). (page11_img3.png)](./images/page11_img3.png)

<!-- END: DEAD_END_NOT_NEEDED (pip install triton fails on Windows Python 3.13; use triton-windows instead) -->

```bat
..\..\..\python_embeded\python.exe -c "import sys, torch; print('Python:', sys.version.split()[0], '| PyTorch:', torch.__version__)"
```

```text
Python: 3.13.14 | PyTorch: 2.14.1+cu130
```

```bat
..\..\..\python_embeded\python.exe -m pip install triton-windows
```

*Fig. 12: Windows Explorer view of `ComfyUI_windows_portable` pointing to `run_nvidia_gpu.bat` for restarting ComfyUI after installing `triton-windows`. (page12_img1.png)*

![Fig. 12: Windows Explorer view of ComfyUI_windows_portable pointing to run_nvidia_gpu.bat for restarting ComfyUI after installing triton-windows. (page12_img1.png)](./images/page12_img1.png)

*Fig. 13: ComfyUI startup console log showing `ComfyUI-Trellis2` failing to import with `ModuleNotFoundError: No module named 'cumesh'`. (page12_img2.png)*

![Fig. 13: ComfyUI startup console log showing ComfyUI-Trellis2 failing to import with ModuleNotFoundError: No module named 'cumesh'. (page12_img2.png)](./images/page12_img2.png)

<!-- BEGIN: DEAD_END_NOT_NEEDED (Prebuilt Torch 2.10 cumesh wheel fails with DLL load failed on PyTorch 2.14.1+cu130 and is uninstalled) -->

```bat
C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes\ComfyUI-Trellis2>dir /s /b wheels\Windows\*cumesh*cp313*.whl
C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes\ComfyUI-Trellis2\wheels\Windows\Torch2100\CUDA 13.1\cumesh-0.0.1-cp313-cp313-win_amd64.whl

..\..\..\python_embeded\python.exe -m pip install "wheels\Windows\Torch2100\CUDA 13.1\cumesh-0.0.1-cp313-cp313-win_amd64.whl"
```

*Fig. 14: Command Prompt output locating and installing the prebuilt `cumesh-0.0.1-cp313-cp313-win_amd64.whl` wheel from `ComfyUI-Trellis2\wheels\Windows\Torch2100\CUDA 13.1`. (page13_img1.png)*

![Fig. 14: Command Prompt output locating and installing the prebuilt cumesh-0.0.1-cp313-cp313-win_amd64.whl wheel from ComfyUI-Trellis2\wheels\Windows\Torch2100\CUDA 13.1. (page13_img1.png)](./images/page13_img1.png)

```bat
..\..\..\python_embeded\python.exe -c "import torch, cumesh; print(cumesh.__file__)"
```

*Fig. 15: Verification command failing with `ImportError: DLL load failed while importing _C` due to an ABI mismatch between the Torch 2.10 `cumesh` wheel and PyTorch `2.14.1+cu130`. (page13_img2.png)*

![Fig. 15: Verification command failing with ImportError: DLL load failed while importing _C due to an ABI mismatch between the Torch 2.10 cumesh wheel and PyTorch 2.14.1+cu130. (page13_img2.png)](./images/page13_img2.png)

```bat
..\..\..\python_embeded\python.exe -m pip uninstall -y cumesh
```

<!-- END: DEAD_END_NOT_NEEDED (Prebuilt Torch 2.10 cumesh wheel fails with DLL load failed on PyTorch 2.14.1+cu130 and is uninstalled) -->

**P:**
```bat
..\..\..\python_embeded\python.exe -c "import sys, torch; print('Python:', sys.version.split()[0], '| PyTorch:', torch.__version__)"
```
```text
Python: 3.13.14 | PyTorch: 2.14.1+cu130
```
but requirements are different: [https://github.com/pixelartistry/PixelArtistry-Animated-Characters/tree/main](https://github.com/pixelartistry/PixelArtistry-Animated-Characters/tree/main) — can I install it on what I have anyway? :P

---

**R:**
**Yes.** You can run PixelArtistry-Animated-Characters on **Python 3.13.14 + PyTorch 2.14.1+cu130**, and your own ComfyUI startup log shows that almost the entire custom-node stack is already loaded and working:

* **Already loaded cleanly (0.0s–0.2s):** `WTiVo-WatertightVoxel-ComfyuiNode`, `ComfyUI-Mesh-Quad-Reconstruct`, `LODTailor-Bake-Forger`, `LODTailor-The-Mesh-Trimmer-ComfyuiNode`, `ComfyUI-UltraTex`, `WTiVo-FastMergeByDistance`, and `UltraTex-ComfyUI-nodes`.
* **Only blocker in your current log:** `ComfyUI-Trellis2` (plus any optional rigging/3D nodes from the workflow JSONs you haven't cloned yet, such as `ComfyUI-UniRig`).

**Why the repo's requirements differ (and what actually breaks)**

Workflow repositories like `PixelArtistry-Animated-Characters` list the older environment snapshot they were tested on (typically Python `3.11`/`3.12` + PyTorch `2.6`–`2.10` + CUDA `12.x`/`13.1`) solely because precompiled Windows `.whl` binaries exist for those older Torch versions.

On your newer **Python 3.13.14 + PyTorch 2.14.1+cu130** environment:

1. **Pure-Python nodes and `triton-windows==3.8.*` work without downgrading.**
2. **Every C++/CUDA `.pyd` extension must be compiled locally.** Prebuilt Windows wheels compiled against Torch `2.10` (`cumesh`, `nvdiffrast`, `flex_gemm`, `o_voxel`) will always fail with `ImportError: DLL load failed` on Torch `2.14.1`.
3. **Never run `pip install -r requirements.txt` blindly** on newly added custom nodes—if a `requirements.txt` pins an older `torch` or `numpy` version, `pip` will overwrite your `2.14.1+cu130` installation.

**How to finish installing on your current Python 3.13.14 + PyTorch 2.14.1+cu130 setup**

1. **Compile the 4 `ComfyUI-Trellis2` C++/CUDA extensions against Torch `2.14.1+cu130`.** Open **x64 Native Tools Command Prompt for VS 2022** (with `CUDA_HOME` pointing to CUDA Toolkit `13.0` and `include/` + `libs/` from Python `3.13.14` inside `python_embeded\`) and build each extension with `--no-build-isolation`:

*(Replace `8.9` with your GPU's compute capability: `8.6` for RTX 30-series, `8.9` for RTX 40-series, `12.0` for RTX 50-series. Check `ComfyUI-Trellis2` for the exact subfolder name of `o_voxel` if its path differs.)*

```bat
cd /d C:\W6\_Progs\ComfyUI_windows_portable
set TORCH_CUDA_ARCH_LIST=12.0
set DISTUTILS_USE_SDK=1
set MAX_JOBS=8
git clone --recursive https://github.com/visualbruno/CuMesh.git _b_cumesh
python_embeded\python.exe -m pip install ./_b_cumesh --no-build-isolation --no-cache-dir
```

```text
C:\W6\_Progs\ComfyUI_windows_portable>dir /b "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA"
v11.8
v12.1
v12.4
v12.6
v12.8

C:\W6\_Progs\ComfyUI_windows_portable>nvidia-smi
Wed Nov 25 16:29:55 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 610.88                 KMD Version: 610.88        CUDA UMD Version: 13.3     |
+-----------------------------------------+------------------------+----------------------+
| GPU  Name                  Driver-Model | Bus-Id          Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
```

Your system has CUDA Toolkits `v11.8` through `v12.8` installed, and your `610.88` display driver (`CUDA UMD 13.3`) already supports CUDA 13.x runtimes, but **CUDA Toolkit `v13.0` (`nvcc 13.0`) is missing**. `torch.utils.cpp_extension` requires an exact `major.minor` match (`13.0`) between `nvcc` and `PyTorch 2.14.1+cu130` before compiling C++/CUDA extensions.

**Download and install CUDA Toolkit 13.0**

* Open the [NVIDIA CUDA Toolkit Archive](https://developer.nvidia.com/cuda-toolkit-archive) and select **CUDA Toolkit 13.0.3** (or any `13.0.x` release) → **Windows** → **x86_64** → **11** (or **10**) → **exe (local)**.
* Run the installer using **Custom (Advanced)**, ensure **CUDA → Development** (`nvcc` compiler, headers, and libraries) is checked, and complete the installation (CUDA 13.0 Windows installers do not bundle or overwrite your existing `610.88` display driver).
* *Verification:* `dir /b "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA"` now lists `v13.0`.

**Configure the VS 2022 build shell for CUDA 13.0 and Blackwell (`12.0`)**

Open **x64 Native Tools Command Prompt for VS 2022** and point the session to `v13.0`:
[https://developer.nvidia.com/cuda-toolkit-archive](https://developer.nvidia.com/cuda-toolkit-archive)

*Fig. 16: NVIDIA CUDA Toolkit Archive webpage highlighting CUDA Toolkit 13.0.3 (April 2026) for download. (page16_img1.png)*

![Fig. 16: NVIDIA CUDA Toolkit Archive webpage highlighting CUDA Toolkit 13.0.3 (April 2026) for download. (page16_img1.png)](./images/page16_img1.png)

*Fig. 17: CUDA Toolkit 13.0 Update 3 Downloads page configured for Windows `x86_64` 11 `exe (local)` with the 2.3 GB installer download button highlighted. (page17_img1.png)*

![Fig. 17: CUDA Toolkit 13.0 Update 3 Downloads page configured for Windows x86_64 11 exe (local) with the 2.3 GB installer download button highlighted. (page17_img1.png)](./images/page17_img1.png)

**Installation & Verification**

1. **Run `cuda_13.0.3_windows.exe`.** Select **Custom (Advanced)**, ensure **CUDA** (specifically **Development** and **Runtime**) is checked, and complete the setup. *(Optional: uncheck **Visual Studio Integration** if you only want the compiler tools without modifying VS 2022 project templates.)*
   *Verification:* `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0\bin\nvcc.exe` exists on disk.
2. **Bind your VS 2022 build prompt to `v13.0` and compile `cumesh`.** Open **x64 Native Tools Command Prompt for VS 2022** and run:

```bat
for /f "usebackq tokens=*" %i in (`"%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vswhere.exe" -latest -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath`) do call "%i\VC\Auxiliary\Build\vcvars64.bat"
```

*Fig. 18: Command Prompt initializing the Visual Studio 2022 Developer Command Prompt (v17.14.4) `x64` build environment via `vcvars64.bat`. (page18_img1.png)*

![Fig. 18: Command Prompt initializing the Visual Studio 2022 Developer Command Prompt (v17.14.4) x64 build environment via vcvars64.bat. (page18_img1.png)](./images/page18_img1.png)

**[BEGIN ADDED]**
Ensure the prompt is in the ComfyUI portable root before running the relative `python_embeded` commands:
```bat
cd /d C:\W6\_Progs\ComfyUI_windows_portable
```
**[END ADDED]**

```bat
if exist python_embeded\include\Python.h (echo HEADERS PRESENT) else (echo HEADERS MISSING)
```

*Fig. 19: Command Prompt check for `python_embeded\include\Python.h` printing `MISSING HEADERS`. (page18_img2.png)*

![Fig. 19: Command Prompt check for python_embeded\include\Python.h printing MISSING HEADERS. (page18_img2.png)](./images/page18_img2.png)

If `HEADERS MISSING` is printed, extract **only** the `include` and `libs` folders from CPython's official `3.13.14` NuGet archive directly into `python_embeded` (zero installation, zero registry or `PATH` changes):

```bat
mkdir _pydev
curl.exe -L "https://www.nuget.org/api/v2/package/python/3.13.14" -o _pydev\py313.zip
tar -xf _pydev\py313.zip -C _pydev tools/include tools/libs
xcopy /E /I /Y _pydev\tools\include python_embeded\include
xcopy /E /I /Y _pydev\tools\libs python_embeded\libs
rmdir /s /q _pydev
```

*Verification:* `python_embeded\include\Python.h` and `python_embeded\libs\python313.lib` exist on disk.
ok

*Fig. 20: Directory check confirming `Python.h` (in `python_embeded\include`) and `python313.lib` (in `python_embeded\libs`) are present after extraction. (page19_img1.png)*

![Fig. 20: Directory check confirming Python.h (in python_embeded\include) and python313.lib (in python_embeded\libs) are present after extraction. (page19_img1.png)](./images/page19_img1.png)

**Compile and install `cumesh` into `python_embeded` for CUDA 13.0 + RTX 5090 (`12.0`)**

In the same `vcvars64`-initialized prompt:

```bat
set "CUDA_HOME=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0"
set "CUDA_PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0"
set "PATH=%CUDA_PATH%\bin;%PATH%"
set TORCH_CUDA_ARCH_LIST=12.0
set DISTUTILS_USE_SDK=1
set MAX_JOBS=8
```

<!-- BEGIN: DEAD_END_NOT_NEEDED (cumesh build fails before cloning Eigen 3.4.0) -->

```bat
python_embeded\python.exe -m pip install ./_b_cumesh --no-build-isolation --no-cache-dir
```

*Fig. 21: Command Prompt error showing `cumesh` wheel compilation failing during ninja build (`RuntimeError: Error compiling objects for extension`). (page19_img2.png)*

![Fig. 21: Command Prompt error showing cumesh wheel compilation failing during ninja build (RuntimeError: Error compiling objects for extension). (page19_img2.png)](./images/page19_img2.png)

<!-- END: DEAD_END_NOT_NEEDED (cumesh build fails before cloning Eigen 3.4.0) -->

```bat
git -C _b_cumesh submodule update --init --recursive
if exist _b_cumesh\third_party\cubvh\third_party\eigen rmdir /s /q _b_cumesh\third_party\cubvh\third_party\eigen
git clone --depth 1 --branch 3.4.0 https://gitlab.com/libeigen/eigen.git _b_cumesh\third_party\cubvh\third_party\eigen
```

<!-- BEGIN: DEAD_END_NOT_NEEDED (cumesh build fails before patching Eigen MathFunctions.h) -->

```bat
python_embeded\python.exe -m pip install ./_b_cumesh --no-build-isolation --no-cache-dir
```

*Fig. 22: Command Prompt error showing `cumesh` wheel compilation failing prior to patching Eigen's `MathFunctions.h`. (page20_img1.png)*

![Fig. 22: Command Prompt error showing cumesh wheel compilation failing prior to patching Eigen's MathFunctions.h. (page20_img1.png)](./images/page20_img1.png)

<!-- END: DEAD_END_NOT_NEEDED (cumesh build fails before patching Eigen MathFunctions.h) -->

Patch file:

```bat
python_embeded\python.exe -c "p=r'_b_cumesh\third_party\cubvh\third_party\eigen\Eigen\src\Core\MathFunctions.h'; s=open(p,encoding='utf-8').read(); assert 'EIGEN_USING_STD(arg)' in s; open(p,'w',encoding='utf-8').write(s.replace('EIGEN_USING_STD(arg)','using std::arg;'))"
python_embeded\python.exe -m pip install ./_b_cumesh --no-build-isolation --no-cache-dir
```
**[BEGIN ADDED]**
Verify `cumesh` and clean up `_b_cumesh`:
```bat
python_embeded\python.exe -c "import torch, cumesh; print(cumesh.__file__)"
rmdir /s /q _b_cumesh
```
**[END ADDED]**
```bat
git clone --recursive https://github.com/NVlabs/nvdiffrast.git _b_nvdiff
python_embeded\python.exe -m pip install ./_b_nvdiff --no-build-isolation --no-cache-dir
python_embeded\python.exe -c "import torch, nvdiffrast.torch as dr; print(dr.__file__)"
rmdir /s /q _b_nvdiff
```

<!-- BEGIN: DEAD_END_NOT_NEEDED (JeffreyXiang/FlexGEMM fails to compile; replaced by erickstryck/FlexGEMM with CL=/std:c++20) -->

```bat
git clone --recursive https://github.com/JeffreyXiang/FlexGEMM.git _b_flex
python_embeded\python.exe -m pip install ./_b_flex --no-build-isolation --no-cache-dir
python_embeded\python.exe -c "import torch, flex_gemm; print(flex_gemm.__file__)"
rmdir /s /q _b_flex
```

*Fig. 23: Command Prompt error showing `flex_gemm` wheel compilation failing and subsequent import throwing `ModuleNotFoundError: No module named 'flex_gemm'`. (page20_img2.png)*

![Fig. 23: Command Prompt error showing flex_gemm wheel compilation failing and subsequent import throwing ModuleNotFoundError: No module named 'flex_gemm'. (page20_img2.png)](./images/page20_img2.png)

<!-- END: DEAD_END_NOT_NEEDED (JeffreyXiang/FlexGEMM fails to compile; replaced by erickstryck/FlexGEMM with CL=/std:c++20) -->

<!-- BEGIN: DEAD_END_NOT_NEEDED (erickstryck/FlexGEMM build fails with C7582 before patching setup.py to c++20) -->

```bat
if exist _b_flex rmdir /s /q _b_flex
git clone --recursive https://github.com/erickstryck/FlexGEMM.git _b_flex
set MAX_JOBS=1
python_embeded\python.exe -m pip install ./_b_flex --no-build-isolation --no-cache-dir -v 2>&1 | findstr /I /C:"FAILED:" /C:"error C" /C:"error:" /C:"fatal error" /C:"Successfully installed"
```

*Fig. 24: Compiler error `C7582` in Torch's `TensorOptions.h` showing bit-field member initializers require at least `/std:c++20` during `flex_gemm` build. (page21_img1.png)*

![Fig. 24: Compiler error C7582 in Torch's TensorOptions.h showing bit-field member initializers require at least /std:c++20 during flex_gemm build. (page21_img1.png)](./images/page21_img1.png)

<!-- END: DEAD_END_NOT_NEEDED (erickstryck/FlexGEMM build fails with C7582 before patching setup.py to c++20) -->

<!-- BEGIN: DEAD_END_NOT_NEEDED (flex_gemm build fails after setup.py patch before setting CL=/std:c++20) -->

```bat
python_embeded\python.exe -c "import re; p=r'_b_flex\setup.py'; s=open(p,encoding='utf-8').read(); s=re.sub(r'c\+\+1[47]','c++20',s); q1,q2=chr(39),chr(34); s=s.replace(q1+'-std=c++20'+q1,q1+'-std=c++20'+q1+','+q1+'/std:c++20'+q1).replace(q2+'-std=c++20'+q2,q2+'-std=c++20'+q2+','+q2+'/std:c++20'+q2); assert 'c++20' in s; open(p,'w',encoding='utf-8').write(s); print('SETUP PATCHED')"
set MAX_JOBS=8
python_embeded\python.exe -m pip install ./_b_flex --no-build-isolation --no-cache-dir
python_embeded\python.exe -c "import torch, flex_gemm; print(flex_gemm.__file__)"
rmdir /s /q _b_flex
```

*Fig. 25: Command Prompt error showing `flex_gemm` build failure after patching `setup.py` before setting `CL=/std:c++20`. (page21_img2.png)*

![Fig. 25: Command Prompt error showing flex_gemm build failure after patching setup.py before setting CL=/std:c++20. (page21_img2.png)](./images/page21_img2.png)

<!-- END: DEAD_END_NOT_NEEDED (flex_gemm build fails after setup.py patch before setting CL=/std:c++20) -->

```bat
git clone --recursive https://github.com/erickstryck/FlexGEMM.git _b_flex
python_embeded\python.exe -c "import re; p=r'_b_flex\setup.py'; s=open(p,encoding='utf-8').read(); s=re.sub(r'c\+\+1[47]','c++20',s); open(p,'w',encoding='utf-8').write(s)"
set "CL=/std:c++20"
set MAX_JOBS=1
python_embeded\python.exe -m pip install ./_b_flex --no-build-isolation --no-cache-dir -v 2>&1 | findstr /I /C:"FAILED:" /C:"error C" /C:"error:" /C:"fatal error" /C:"Successfully installed"
rmdir /s /q _b_flex
```
**[BEGIN ADDED]**
*(Note: `o_voxel` is compiled in the next block below, so `ALL 5 READY` succeeds after completing that `o-voxel` step.)*
**[END ADDED]**
```bat
python_embeded\python.exe -c "import triton, cumesh, flex_gemm, nvdiffrast.torch, o_voxel; print('ALL 5 READY')"
```

```bat
if exist _b_t2 rmdir /s /q _b_t2
git clone --depth 1 https://github.com/visualbruno/TRELLIS.2.git _b_t2
if exist _b_t2\o-voxel\third_party\eigen rmdir /s /q _b_t2\o-voxel\third_party\eigen
git clone --depth 1 --branch 3.4.0 https://gitlab.com/libeigen/eigen.git _b_t2\o-voxel\third_party\eigen
python_embeded\python.exe -c "p=r'_b_t2\o-voxel\third_party\eigen\Eigen\src\Core\MathFunctions.h'; s=open(p,encoding='utf-8').read(); assert 'EIGEN_USING_STD(arg)' in s; open(p,'w',encoding='utf-8').write(s.replace('EIGEN_USING_STD(arg)','using std::arg;')); print('EIGEN PATCHED')"
for /f "usebackq tokens=*" %i in (`"%ProgramFiles(x86)%\Microsoft Visual Studio\Installer\vswhere.exe" -latest -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath`) do call "%i\VC\Auxiliary\Build\vcvars64.bat"
set "CUDA_HOME=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0"
set "CUDA_PATH=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.0"
set "PATH=%CUDA_PATH%\bin;%PATH%"
set TORCH_CUDA_ARCH_LIST=12.0
set DISTUTILS_USE_SDK=1
set "CL=/std:c++20"
set MAX_JOBS=8
python_embeded\python.exe -m pip install ./_b_t2/o-voxel --no-build-isolation --no-cache-dir
python_embeded\python.exe -c "import triton, cumesh, flex_gemm, nvdiffrast.torch, o_voxel; from o_voxel.convert import tiled_flexible_dual_grid_to_mesh; print('ALL 5 READY')"
rmdir /s /q _b_t2
```

Run ComfyUI

2. **Models**

| File | Folder | Source |
| --- | --- | --- |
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
| `ultratex_flux2.safetensors` | `loras` | [ModelScope Yibo-Zhang/UltraTex](https://www.modelscope.ai/models/Yibo-Zhang/UltraTex): `flux2/lora/dit_lora.safetensors` → rename |
| `ultratex_flux2_mr.safetensors` | `loras` | ModelScope Yibo-Zhang/UltraTex: `flux2_mr/lora/dit_lora.safetensors` → rename |
| `ultratex_flux2_decoder.pt` | `ultratex` (create it) | ModelScope Yibo-Zhang/UltraTex: `flux2/decoder.pt` → rename |

Both LoRAs are called `dit_lora.safetensors` on ModelScope – rename each one right after downloading, or the second overwrites the first.

3. **Workflows** – copy the two JSONs from `workflows` into `ComfyUI\user\default\workflows\PixelArtistry`, and set the Blender path node once (use forward slashes, e.g. `D:/Blender/blender.exe`).

[https://github.com/pixelartistry/PixelArtistry-Animated-Characters/tree/main/workflows](https://github.com/pixelartistry/PixelArtistry-Animated-Characters/tree/main/workflows)

*Fig. 26: GitHub `workflows` directory highlighting `PixelArtistry_05_Image_to_LowPoly_Character_UltraTex.json` and `PixelArtistry_05p_Image_to_LowPoly_Prop_UltraTex.json` for copying into ComfyUI. (page23_img1.png)*

![Fig. 26: GitHub workflows directory highlighting PixelArtistry_05_Image_to_LowPoly_Character_UltraTex.json and PixelArtistry_05p_Image_to_LowPoly_Prop_UltraTex.json for copying into ComfyUI. (page23_img1.png)](./images/page23_img1.png)

---

I have had to restart ComfyUI 2 times to not get errors when 2 times dropped on the workflow

*Fig. 27: Full overview of the PixelArtistry Image-to-LowPoly Character UltraTex workflow graph on the ComfyUI canvas. (page24_img1.png)*

![Fig. 27: Full overview of the PixelArtistry Image-to-LowPoly Character UltraTex workflow graph on the ComfyUI canvas. (page24_img1.png)](./images/page24_img1.png)

set image

*Fig. 28: ComfyUI Load Image node ("Upload Input Image Here") loaded with the front-view T-pose character image `01_front_00002.png` (1024x1024). (page25_img1.png)*

![Fig. 28: ComfyUI Load Image node ("Upload Input Image Here") loaded with the front-view T-pose character image 01_front_00002.png (1024x1024). (page25_img1.png)](./images/page25_img1.png)

set blender path

*Fig. 29: ComfyUI "Blender path - set once" STRING node being edited with the Blender executable path inside quotes, alongside the VRAM settings table. (page26_img1.png)*

![Fig. 29: ComfyUI "Blender path - set once" STRING node being edited with the Blender executable path inside quotes, alongside the VRAM settings table. (page26_img1.png)](./images/page26_img1.png)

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

`cellocut_gpupr_fast.pyd` and `cppmodules.cp312-win_amd64.pyd` were linked against **PyTorch 2.8.x** (`2.8.61` is PyTorch 2.8.0's internal MSVC/libtorch version). For your RTX 5090 (`sm_120`), install `torch==2.8.0` from the `cu128` index into `_py312` (CUDA 12.8 is the first PyTorch 2.8 build with native Blackwell `sm_120` kernels).

Run the 3 commands below to lock WTiVo onto `torch==2.8.0+cu128` inside `_py312`, verify its C++/CUDA extensions load cleanly, and patch `inprocess.py` so ComfyUI uses `_py312\python.exe` automatically:

1. **Install `torch==2.8.0+cu128` into `_py312`.** From `C:\W6\_Progs\ComfyUI_windows_portable`, execute:

   ```bat
   cd /d C:\W6\_Progs\ComfyUI_windows_portable
   set "WTIVO_DIR=ComfyUI\custom_nodes\WTiVo-WatertightVoxel-ComfyuiNode"
   "%WTIVO_DIR%\_py312\python.exe" -m pip install --force-reinstall "torch==2.8.0" --index-url https://download.pytorch.org/whl/cu128
   ```

   *Verification:* `pip` completes with `Successfully installed torch-2.8.0+cu128`.

2. **Verify WTiVo's `cp312` binaries load without `DLL load failed`.**

   ```bat
   "%WTIVO_DIR%\_py312\python.exe" -c "import sys, os, torch; b=os.path.abspath(r'%WTIVO_DIR%\build'); os.add_dll_directory(b); sys.path.insert(0, b); import cppmodules, cellocut_gpupr_fast, cellocut_vdb_watertight; print('WTIVO CP312 BACKEND OK')"
   ```

   *Verification:* Terminal prints `WTIVO CP312 BACKEND OK`.

3. **Bind `inprocess.py` to `_py312\python.exe` and re-run ComfyUI.**

   ```bat
   python_embeded\python.exe -c "p=r'%WTIVO_DIR%\inprocess.py'; s=open(p,encoding='utf-8').read(); old='        cmd = [\n            sys.executable, wtivo_script,'; new='        _py312 = os.path.join(os.path.dirname(os.path.abspath(__file__)), \"_py312\", \"python.exe\")\n        _worker_py = _py312 if os.path.exists(_py312) else sys.executable\n        cmd = [\n            _worker_py, wtivo_script,'; open(p,'w',encoding='utf-8').write(s.replace(old, new)) if old in s else None; assert '_py312' in open(p,encoding='utf-8').read(); print('INPROCESS READY')"
   ```

   *Verification:* Terminal prints `INPROCESS READY`. Click **Run** in ComfyUI (no restart needed)—Node 327 (`WTiVoNativeMeshToMesh`) will execute through `_py312` and pass the watertight mesh to LODTailor.

Run ComfyUI

---

Now goes ok (we have built a separate Python and PyTorch installation only for WTiVo as it is in Requirements)

*Fig. 30: ComfyUI node graph showing `3 - WTiVo (make watertight)` executing successfully in green, with the quoted Blender path STRING node on the bottom left. (page31_img1.png)*

![Fig. 30: ComfyUI node graph showing 3 - WTiVo (make watertight) executing successfully in green, with the quoted Blender path STRING node on the bottom left. (page31_img1.png)](./images/page31_img1.png)

*Fig. 31: ComfyUI workflow failure on Node 328 (`4 - LODTailor - lighter + stays watertight`) reporting `FileNotFoundError: [WinError 2] The system cannot find the file specified`. (page32_img1.png)*

![Fig. 31: ComfyUI workflow failure on Node 328 (4 - LODTailor - lighter + stays watertight) reporting FileNotFoundError: [WinError 2] The system cannot find the file specified. (page32_img1.png)](./images/page32_img1.png)

WTiVo succeeded and produced a verified watertight mesh (`8,377,340` vertices / `16,754,768` faces, `watertight=True`, `bad_edge_groups=0`).
`LODTailorTheMeshTrimmer` (Node 328) failed on `subprocess.run(command)` with `FileNotFoundError: [WinError 2]` because the `blender_path` passed from the workflow's `Blender path - set once` STRING node (`C:\W6\_Progs\blender\blender.exe`) does not exist at that exact path on disk.

1. **Locate your actual `blender.exe` installation path.** Run this in `cmd.exe` to find where Blender is installed on `C:\W6` or `C:\Program Files`:

   ```bat
   dir /s /b C:\W6\blender.exe "C:\Program Files\Blender Foundation\blender.exe" 2>nul
   ```

   *(If nothing prints, download and extract Blender 4.2+ LTS portable into `C:\W6\_Progs\blender\` so `C:\W6\_Progs\blender\blender.exe` exists.)*

2. **Verify the executable path LODTailor is attempting to launch (optional confirmation).** If `dir` shows `blender.exe` is already at `C:\W6\_Progs\blender\blender.exe`, inspect lines 975–1005 of `LODTailor-The-Mesh-Trimmer-ComfyuiNode\__init__.py` to see what `command[0]` is set to:

   ```bat
   python_embeded\python.exe -c "lines=open(r'C:\W6\_Progs\ComfyUI_windows_portable\ComfyUI\custom_nodes\LODTailor-The-Mesh-Trimmer-ComfyuiNode\__init__.py',encoding='utf-8').readlines(); print(''.join(f'{i+1}: {l}' for i,l in enumerate(lines[970:1005], 970)))"
   ```

3. **Update the `Blender path - set once` node in ComfyUI and re-run.**
   * On the ComfyUI canvas (bottom-left of the `1 Watertight High-Poly` group), paste the exact path returned in Step 1 (e.g., `C:\W6\_Progs\blender-4.3.2-windows-x64\blender.exe` or `C:\Program Files\Blender Foundation\Blender 4.3\blender.exe`) into the `Blender path - set once` STRING node (without surrounding quotes).
   * That single STRING node feeds both `4 - LODTailor` and `8 - Bake Forger` downstream. Click **Run** in ComfyUI—nodes 1–3 are already cached if inputs haven't changed, or will re-execute cleanly through LODTailor and Bake Forger.

Remove quotations

*Fig. 32: Close-up of the ComfyUI "Blender path - set once" STRING node highlighting the surrounding quotation marks around `"C:\W6\_Progs\blender\blender.exe"` to remove. (page33_img1.png)*

![Fig. 32: Close-up of the ComfyUI "Blender path - set once" STRING node highlighting the surrounding quotation marks around "C:\W6\_Progs\blender\blender.exe" to remove. (page33_img1.png)](./images/page33_img1.png)

The three commands concatenated into a single line without newlines when pasted. Run them joined with `&&`:

```bat
cd /d C:\W6\_Progs\ComfyUI_windows_portable && C:\W6\_Progs\blender\blender.exe --version && findstr /S /N /I "import_scene.obj export_scene.obj use_auto_smooth" ComfyUI\custom_nodes\LODTailor-*
```

1. **Confirm output:** Blender 5.3.x prints, and `findstr` outputs nothing (meaning both LODTailor nodes already use the modern Blender 5.x import/export API).
2. **Fix the ComfyUI node:** In the `Blender path - set once` STRING node on your canvas, remove the surrounding quotes so the value is `C:\W6\_Progs\blender\blender.exe` instead of `"C:\W6\_Progs\blender\blender.exe"`, then click **Run**.