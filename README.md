# Orion4D MetaPrompt Custom Nodes for ComfyUI

An advanced, high-productivity prompt engineering suite for **ComfyUI**. This package introduces modal web interfaces (APIs) built directly into ComfyUI to seamlessly combine structured text lists, manual text blocks, and local LLM features via **Ollama** (both text enrichment and vision capabilities) without cluttering your node graph.

---

## 🚀 Features Overview

* **🧠 MetaPrompt Node:** A dynamic prompt builder that reads text lists (`.txt` / `.csv`) and manual chunks. Features separate text separators, independent randomization seeds, and a fully reactive embedded `.txt/.csv` directory browser within a popup modal window.
* **🧠 MetaPrompt Ollama Node:** Inherits the core block prompt builder and injects a runtime prompt enhancement step utilizing your local Ollama models (`/api/chat` or `/api/generate`). Perfect for automatically upgrading sparse concept ideas into highly detailed generation prompts.
* **🖼️ ImageToPrompt Ollama Node:** A dedicated local vision captioning node. Connect a standard ComfyUI `IMAGE` tensor input or configure a continuous batch folder scan to leverage local visual large language models (VLLMs) for generating precise descriptive prompts.

---

## 🛠️ Installation

### Method 1: Via ComfyUI Manager (Recommended)
1. Open the **ComfyUI Manager** inside your ComfyUI interface.
2. Search for `Orion4D MetaPrompt`.
3. Click **Install**, then restart ComfyUI.

### Method 2: Manual Installation
Clone this repository directly into your ComfyUI `custom_nodes` directory:

```bash
cd /path/to/ComfyUI/custom_nodes/
git clone [https://github.com/your-username/Orion4D_MetaPrompt.git](https://github.com/your-username/Orion4D_MetaPrompt.git)
```
Restart your ComfyUI server after cloning.

> 💡 **Prerequisite for LLM Features:** To use the Ollama nodes, ensure you have [Ollama installed locally](https://ollama.com/) and running (`ollama serve`). Make sure to pull the models you wish to use (e.g., `ollama pull llama3`, `ollama pull llava`).

---

## 📖 Deep Node Reference

### 1. 🧠 MetaPrompt (`PyCodeMax_MetaPrompt`)
Designed to eliminate spaghetti workflows caused by hundreds of combined primitive strings or random selectors.

* **Modal UI UI Interface:** Click **"Open APP"** on the node to open a full-screen environment.
* **Dynamic Chaining:** Add as many blocks as you want. Arrange them using the drag-and-drop handles (`⠿`).
* **Advanced Seed Rules:** Control how elements are picked from text lists on each queue run:
  * `Manual / Select`: Stays locked onto the line you manually choose or edit.
  * `Randomize`: Pick a random line every queue using an independent seed.
  * `Increment / Decrement`: Sequentially cycle through lines step-by-step.
* **Path Safety:** Configurable security settings allow you to map custom external paths alongside the built-in `{COMFY}` and `{CUSTOM}` tokens.

### 2. 🧠 MetaPrompt Ollama (`PyCodeMax_MetaPromptOllama`)
Combines structured list generation with advanced LLM prompt expansion.

* **Prompt Upgrading:** Takes the assembled output from your lists/text blocks and passes it through an instruction layer to expand detail, lighting, camera angles, and art styles.
* **Smart Retry & Fallbacks:** If local generation occasionally returns an empty response or an exact copy of the source text, the node automatically retries without a seed or safely falls back to the raw source prompt to prevent breaking your generation pipeline.
* **Global Presets:** Save and recall specific Ollama system parameters, model mappings, and engineering instructions onto your disk inside `ollama_presets/`.

### 3. 🖼️ ImageToPrompt Ollama (`PyCodeMax_ImageToPromptOllama`)
A dedicated single-image/batch folder visual interrogator optimized for modern local VLLMs.

* **Dual Input Pipeline:**
  * **Connected Input:** Connect any upstream ComfyUI Image tensor.
  * **Batch Folder Input:** Specify a folder path (supports `{COMFY}` and `{CUSTOM}` path shortcuts). The node scans, filters extensions (`.png`, `.jpg`, `.webp`, `.bmp`), and processes images sequentially.
* **Consolidated Optimization:** Automatically handles non-standard color channels, pastes transparent alpha backgrounds onto clean white canvas surfaces, and performs smart downsizing safely before encoding to base64—preventing massive HTTP memory overhead leaks on local infrastructure.
* **API Targets:** Auto-detects endpoint routing, testing `/api/generate` first since local vision weights perform significantly more reliably here compared to chat formatting wrappers.

---

## 📂 File Architecture

```text
Orion4D_MetaPrompt/
├── __init__.py                  # Package initialization and ComfyUI node mappings
├── metaprompt.py                # Core Python logic, security checking, and path APIs
├── metaprompt.js                # App UI for the base MetaPrompt node
├── metaprompt_ollama.py         # Ollama text integration logic
├── metaprompt_ollama.js         # App UI for MetaPrompt Ollama
├── image_to_prompt_ollama.py    # Vision interrogation core & processing wrappers
├── image_to_prompt_ollama.js    # App UI for the Vision node
├── lists/                       # Default folder for your .txt & .csv wildcard files
├── ollama_presets/              # Directory where text presets are saved
└── vision_presets/              # Directory where vision configuration presets are saved
```

---

## 🔒 Security & Path Resolving

To prevent workflows from breaking across different host operating systems or running environments, all folder structures use safe token wrappers:
* `{COMFY}`: Points directly to your root `ComfyUI/` base operating path.
* `{CUSTOM}`: Points to an additional arbitrary outside directory mapped inside the **Global settings** layout in the APP menu.

Paths are thoroughly checked using an explicit folder containment algorithm (`_is_safe_path`) before any data transactions take place, protecting your native file system layout from unauthorized breakout injections.

## 📄 License
This project is licensed under the MIT License. Feel free to copy, modify, and distribute it as needed.
