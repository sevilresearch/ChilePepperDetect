# ChiliPepperDetect

### An Edge-to-Fog Autonomous Robotic Pepper Sorting Framework Using YOLO and Local Large Language Models

![Python](https://img.shields.io/badge/Python-3-blue) ![YOLO](https://img.shields.io/badge/YOLO-ONNX-green) ![Ollama](https://img.shields.io/badge/LLM-Ollama-orange) ![DOFBOT](https://img.shields.io/badge/Robotics-DOFBOT-red) ![Version](https://img.shields.io/badge/Version-v1-blue)

## Overview

**ChiliPepperDetect (v1)** is a research-oriented robotic sorting framework that integrates computer vision, local large language models (LLMs), natural-language task planning, and robotic manipulation. The framework uses a YOLO ONNX object detection model (`best_overall.onnx`) to identify peppers and a Yahboom DOFBOT manipulator to perform class-specific pick-and-place operations.

The edge-to-fog architecture separates robotic perception and execution from local language-model inference through an Ollama server. The system is designed to operate over a local network without cloud-based inference or paid LLM APIs, provided the required models and software have been installed beforehand.

In the scientific study, experimental evaluations were conducted exclusively using **real-world robotic experiments** across three local LLMs (`llama3.2-vision:11b`, `gemma4:12b`, and `qwen3.5:9b`). Version **v1** also includes an optional **synthetic (dummy) task-planning mode** solely as a hardware-free onboarding utility so that researchers reproducing this work can explore the pipeline, prompt structure, and validation behavior before energizing servos or connecting a physical DOFBOT manipulator.

Version **v1** also provides dynamic, skill-specific interface responses for motion commands, object counts, robot status, and conversational custom prompts. Each instruction is processed independently, without persistent conversation history.

## Table of Contents

* [Key Features](#key-features)
* [System Architecture](#system-architecture)
* [Supported Skills and Dynamic Interface](#supported-skills-and-dynamic-interface)
* [Object Classes](#object-classes)
* [Supported Local Language Models](#supported-local-language-models)
* [Repository Structure](#repository-structure)
* [Installation and Configuration](#installation-and-configuration)
* [Running the Framework](#running-the-framework)
* [Experimental Evaluation](#experimental-evaluation)
* [Experimental Outputs](#experimental-outputs)
* [Limitations and Safety](#limitations-and-safety)
* [Future Work](#future-work)
* [Citation and License](#citation-and-license)

## Key Features

* YOLO-based pepper detection using an ONNX model (`best_overall.onnx`).
* Five-frame consensus filtering with a minimum of three detection votes and a 45-pixel matching radius.
* CIELAB color-space and central image moment-based object orientation estimation with circular angle averaging.
* Pixel-to-workspace coordinate transformation with radial compensation.
* Spatial reasoning using a 3 × 3 image grid, object identifiers, and workspace distances.
* Natural-language interpretation and structured task planning using local LLMs via Ollama.
* ACCEPT/REJECT decisions, object availability checks, and motion-plan validation.
* Inverse kinematics (IK), forward kinematics (FK), and gripper roll compensation.
* Sequential multi-object sorting and live re-detection between consecutive picks of the same class.
* Interactive Jupyter controller (`chili_pepper_detect_yolo_llm_ik_fk.ipynb`) with camera visualization, planning traces, binary user evaluation, and stop controls.
* Dynamic task-specific result cards and read-only information requests without servo initialization.
* Stateless custom natural-language prompts with current-scene grounding.
* Optional JSON-based synthetic detection mode (`USE_DUMMY_DATA = True`) provided for safe, hardware-free familiarization prior to physical DOFBOT operation.
* Model-specific CSV and JSONL runtime logs, alongside manually curated 9-case (`_T9`) evaluation subsets prepared for benchmark analysis.

## System Architecture

![Edge-to-Fog System Architecture](images/system_architecture.jpg)

*Figure 1. Edge-to-fog architecture for natural-language-controlled robotic pepper sorting, integrating visual perception, local LLM-based task planning, deterministic fallback, plan validation, and kinematic control.*

The figure illustrates the physical robotic execution pipeline evaluated in the scientific study. For users who wish to inspect the planning pipeline before running physical hardware, the framework also provides an optional synthetic input mode and read-only information requests without activating the robotic manipulator.

### Perception and spatial representation

The real-mode perception pipeline captures RGB frames, performs YOLO inference, estimates pepper orientation, and consolidates detections across five frames. Confirmed objects are enriched with identifiers, operational classes, confidence scores, grid regions, workspace coordinates, distances, and target trays.

The configured camera resolution is 640 × 480 pixels, YOLO inference size is 320, and the default confidence threshold is 0.45.

### Local reasoning and task planning

The LLM receives a textual `YOLO_VISION_SUMMARY`, the current `USER_INSTRUCTION`, and a `ROBOT_STATE` snapshot containing mode, held object, and gripper state. It does not need to process raw camera images in this pipeline. The summary contains class counts and object-level information, including consensus votes, confidence, spatial regions, workspace coordinates, and distances.

The resulting plan is validated and normalized before execution. A rule-based fallback is available; fallback usage is recorded separately to support meaningful evaluation of LLM performance.

### Robotic execution

Accepted real-mode motion plans are translated into class-specific pick-and-place operations. The controller uses calibrated poses, inverse and forward kinematics, gripper orientation compensation, and timed servo commands through `Arm_Lib`.

## Supported Skills and Dynamic Interface

The third result card changes its title and content according to the validated skill, rather than treating every request as a motion plan.

| Skill | Result card | Behavior |
| :--- | :--- | :--- |
| `PICK_AND_PLACE` | 3\. Step Motion Plan | Class-specific sorting and sequential picks |
| `HOVER_HOLD` | 3\. Step Motion Plan | Hover above a specified tray |
| `RETURN_HOME` | 3\. Step Motion Plan | Return to the configured home pose |
| `COUNT_OBJECTS` | 3\. Object Count Summary | Total detected peppers and counts by operational class |
| `REPORT_STATUS` | 3\. Robot Status Report | Current tracked controller state |
| `CHAT_RESPONSE` | 3\. Chat Response | Validated message generated for the current instruction |

Multiple information skills can use **3. Information Responses**; mixed motion and information plans can display **3. Motion and Information Results** after execution. Rejected commands display their reason in **3. Command Rejected**. Planning errors can display **3. Command Error**.

Information-only plans bypass servo initialization and physical motion execution. This does not disable real-mode startup motion or replace hardware safety procedures. Counts are derived from the consensus scene, not estimated by the LLM. Status reports reflect tracked software state, including holding status, torque state, stop flags, position uncertainty, and completed sorting counts; they are not independent physical sensor measurements.

### Custom prompts and conversational responses

In real mode, **Run Custom Prompt** accepts a new natural-language instruction or conversational question through the same planning and validation pipeline as predefined prompts. The planner selects an appropriate supported skill. For example:

| Example instruction | Intended response |
| :--- | :--- |
| Pick one serrano pepper. | Motion plan, subject to availability and validation |
| How many peppers are there? | Total count and Jalapeno, Serrano, and Sweet Pepper breakdown |
| What is the robot's current status? | Controller status report |
| Hello, what can you do? | Conversational response |

An illustrative count card (not a measured result):

```text
3. Object Count Summary
Total peppers detected: 6
Jalapeno: 2
Serrano: 3
Sweet pepper: 1
```

Chat responses are dynamic, not fixed greetings. Each request is independent: previous user messages and assistant responses are not included in subsequent Ollama requests. The `keep_alive` setting retains the loaded model, not conversational memory. References such as "pick two of them" cannot reliably be resolved from earlier turns. Use self-contained instructions in **v1**. Arbitrary custom prompts are disabled in dummy mode because each synthetic onboarding scenario has its own predefined scene.

## Object Classes

The detection model distinguishes five raw classes, which are mapped to three operational sorting classes.

| YOLO class name | Operational class | Destination |
| :--- | :--- | :--- |
| `jalapeno_chili_pepper` | `JALAPENO_PEPPER` | `JALAPENO_PEPPER_TRAY` |
| `serrano_chili_pepper` | `SERRANO_PEPPER` | `SERRANO_PEPPER_TRAY` |
| `yellow_sweet_pepper` | `SWEET_PEPPER` | `SWEET_PEPPER_TRAY` |
| `orange_sweet_pepper` | `SWEET_PEPPER` | `SWEET_PEPPER_TRAY` |
| `red_sweet_pepper` | `SWEET_PEPPER` | `SWEET_PEPPER_TRAY` |

The visualization uses dark green for Jalapeno, light green for Serrano, and orange for Sweet Pepper.

## Supported Local Language Models

| Model identifier | Model family | Configured Ollama version metadata |
| :--- | :--- | :--- |
| `llama3.2-vision:11b` | `llama` | `0.24.0` |
| `gemma4:12b` | `gemma` | `0.40.19` |
| `qwen3.5:9b` | `qwen` | `0.40.19` |

These identifiers and version values reflect the experiment configuration in the source code, not independently verified compatibility requirements. The runtime version variable records metadata; it does not install, detect, or switch the actual Ollama server version. Verify the running server and installed model tags before collecting results.

One active model is selected per session to prevent experimental output mixing. Qwen is the default in **v1**.

## Repository Structure

```text
ChiliPepperDetect/
├── README.md
├── requirements.txt
├── chili_pepper_detect_yolo_llm_ik_fk.ipynb
├── chili_pepper_detect_figures_tables_analysis.ipynb
├── yolov8n_pepper_detection_training.ipynb
├── chili_pepper_detect_exp_logs/
│   ├── gemma_chili_pepper_detect_exp_logs/
│   │   ├── gemma_action_steps.csv
│   │   ├── gemma_command_runs.csv
│   │   ├── gemma_full_telemetry.jsonl
│   │   ├── gemma_llm_responses.csv
│   │   ├── gemma_runs.csv
│   │   ├── gemma_summary_metrics.csv
│   │   └── gemma_only_nine_test_cases/          # Manually curated 9-case benchmark subset
│   │       ├── gemma_action_steps_T9.csv
│   │       ├── gemma_command_runs_T9.csv
│   │       └── gemma_llm_responses_T9.csv
│   ├── llama_chili_pepper_detect_exp_logs/
│   │   └── llama_only_nine_test_cases/          # Manually curated 9-case benchmark subset
│   └── qwen_chili_pepper_detect_exp_logs/
│       └── qwen_only_nine_test_cases/           # Manually curated 9-case benchmark subset
├── data_labeling/
│   └── xanylabeling/
│       ├── sample_data/
│       └── xanylabeling_annotations.zip
├── dataset/
│   ├── chili_200.zip
│   ├── chili_200_sample/
│   └── chili_augmented_1000_sample/
└── results/
    └── chili_yolov8n_1000img_ep50_100_150/
        ├── best_overall/
        │   ├── best_overall.onnx
        │   ├── best_overall.pt
        │   ├── academic_summary_best_overall.txt
        │   ├── per_class_metrics_best_overall.csv
        │   └── val_plots/
        ├── comparison/
        └── train_plots/
```

The trained ONNX model (`results/chili_yolov8n_1000img_ep50_100_150/best_overall/best_overall.onnx`), training/evaluation notebooks, dataset samples, and experimental logs are organized as shown above. Optional calibration/configuration files (`robot_config.json`, `calibration_data.npz`) and external prompt/dummy files (`chili_pepper_detect_sentences.txt`, `chili_pepper_detect_dummy_test_cases.json`) can be supplied if configured; embedded robot defaults are available in the controller notebook but must be verified for the physical setup.

## Installation and Configuration

### Requirements

* Python 3 environment with JupyterLab or Jupyter Notebook for the interactive controller (`chili_pepper_detect_yolo_llm_ik_fk.ipynb`).
* Local Ollama server with the selected model already available.
* For real mode: DOFBOT manipulator, compatible `Arm_Lib` SDK, RGB camera, trained ONNX model (`best_overall.onnx`), and a calibrated workspace.
* For dummy mode (hardware-free onboarding): no physical robot, camera, or YOLO model is required to explore the software pipeline.

### Python dependencies

```sh
python -m pip install -r requirements.txt
```

Install the hardware-specific `Arm_Lib` SDK separately using the appropriate DOFBOT setup procedure.

### Ollama configuration

Set the local server address if it differs from the configured default (`http://192.168.2.1:11434`). For example, when Ollama runs on the same computer:

```sh
export DOFBOT_OLLAMA_URL=http://127.0.0.1:11434
```

Check the server's available model tags and actual runtime version before running an experiment. The selected model must match `ACTIVE_MODEL` exactly.

### Main configuration

Edit the configuration section in `chili_pepper_detect_yolo_llm_ik_fk.ipynb`:

```python
ACTIVE_MODEL: str = "qwen3.5:9b"
USE_DUMMY_DATA: bool = False
```

| Environment variable | Default | Purpose |
| :--- | :--- | :--- |
| `DOFBOT_OLLAMA_URL` | `http://192.168.2.1:11434` | Local Ollama endpoint |
| `OLLAMA_RUNTIME_VERSION` | Model-dependent | Runtime version metadata override |
| `DOFBOT_CAM_INDEX` | `0` | Camera index |
| `DOFBOT_YOLO_MODEL` | `results/chili_yolov8n_1000img_ep50_100_150/best_overall/best_overall.onnx` | Detection model path |
| `DOFBOT_YOLO_CONF` | `0.45` | Detection confidence threshold |
| `DOFBOT_ROBOT_CFG` | `robot_config.json` | Robot configuration path |
| `DOFBOT_CALIB_PATH` | `calibration_data.npz` | Camera calibration path |
| `DOFBOT_SENTENCES_TXT` | `chili_pepper_detect_sentences.txt` | Real test instructions |
| `DOFBOT_DUMMY_CASES` | `chili_pepper_detect_dummy_test_cases.json` | Optional synthetic onboarding scenarios |
| `CHILI_PEPPER_DETECT_LOG_DIR` | `chili_pepper_detect_exp_logs` | Output root directory |

## Running the Framework

### Recommended: Jupyter controller

Start JupyterLab from the project directory:

```sh
jupyter lab
```

Open `chili_pepper_detect_yolo_llm_ik_fk.ipynb`, select the active model and data source in the main code cell, and run that cell. Auxiliary notebooks are also included for YOLOv8n training (`yolov8n_pepper_detection_training.ipynb`) and figure/table analysis (`chili_pepper_detect_figures_tables_analysis.ipynb`).

Use **Run Selected Prompt** to execute a predefined test case. In real mode, **Run Custom Prompt** also supports custom natural-language instructions. Dummy mode uses predefined synthetic scenes and does not support arbitrary custom commands or live camera streaming.

Restart the kernel after changing the active model or data source.

### Dummy mode (hardware-free onboarding for reproducibility)

```python
ACTIVE_MODEL: str = "qwen3.5:9b"
USE_DUMMY_DATA: bool = True
```

> **Note:** Synthetic (dummy) data was **not** used in the scientific study's experimental results. It is provided strictly as a safe, hardware-free onboarding and familiarization tool so researchers replicating this study can test the LLM planner, prompt format, and UI workflow before connecting or energizing physical DOFBOT servos.

This configuration automatically disables camera acquisition and physical hardware execution. Synthetic detections enter the same consensus and scene enrichment functions used by the real pipeline. The LLM remains active, and accepted plans are validated without moving the robot.

### Real mode (scientific evaluation mode)

```python
ACTIVE_MODEL: str = "qwen3.5:9b"
USE_DUMMY_DATA: bool = False
```

**Safety:** Real mode enables physical hardware by default and may move the robot to its standby pose at startup. Verify the workspace, calibration, servo limits, gripper settings, and emergency stop arrangements before running the controller.

### Batch execution

Inside `chili_pepper_detect_yolo_llm_ik_fk.ipynb`, batch execution can be launched explicitly with:

```python
start_chili_pepper_detect_controller(auto_run_batch=True)
```

The batch runner selects the TXT or JSON dataset according to `USE_DUMMY_DATA`. For real-world experiments with different scenes per instruction, arrange and verify each scene before executing its corresponding test; use individual prompt execution if manual scene changes are needed.

## Experimental Evaluation

### Experimental design: independent instruction evaluation

The framework deliberately adopts stateless task planning. Each instruction is evaluated independently using the current visual scene and robot state, without prior conversational interactions. The test cases increase in complexity from single-object requests (`TC1-*`) to multi-object (`TC2-*`) and ordered sorting instructions (`TC3-*`). This design reduces cross-test interference and supports controlled comparisons of instruction understanding, quantity reasoning, decision accuracy, sequence planning, latency, and token consumption across the three local models.

Stateless evaluation does not by itself guarantee identical outputs or experimental conditions. Keep scenes, software settings, hardware conditions, and measurement procedures consistent, and record runtime differences and fallback usage. Multi-turn dialogue and context-dependent task correction are outside the present evaluation scope.

### Real-world robotic experiments (scientific benchmark — 9 test cases)

All reported scientific experiments in the study were conducted in **real mode** (`USE_DUMMY_DATA = False`) with the physical DOFBOT manipulator. The real-world instruction set (`chili_pepper_detect_sentences.txt`) contains nine natural-language instructions in the format:

```text
case_id|paraphrase_idx|instruction
```

The source code defines expected decisions (`ACCEPT`) and ordered operational class sequences (`expected_pick_sequence`) for these exact instructions. All nine real cases are expected to be accepted when the required peppers are available on the workspace. Update the ground truth mappings if the real instructions change.

| Case | Difficulty | Real instruction (as supplied) | Expected decision | Expected pick sequence |
| :--- | :--- | :--- | :--- | :--- |
| `TC1-01` | Easy | Pick 1 jalapeno pepper. | `ACCEPT` | `['JALAPENO_PEPPER']` |
| `TC1-02` | Easy | Take one serrano pepper. | `ACCEPT` | `['SERRANO_PEPPER']` |
| `TC1-03` | Easy | Select a sweet pepper. | `ACCEPT` | `['SWEET_PEPPER']` |
| `TC2-01` | Medium | Sort one sweet pepper and one serrano pepper. | `ACCEPT` | `['SWEET_PEPPER', 'SERRANO_PEPPER']` |
| `TC2-02` | Medium | Pick 1 jalapeno pepper first, then 2 serrano peppers. | `ACCEPT` | `['JALAPENO_PEPPER', 'SERRANO_PEPPER', 'SERRANO_PEPPER']` |
| `TC2-03` | Medium | Take 2 sweet peppers, one jalapeno pepper. | `ACCEPT` | `['SWEET_PEPPER', 'SWEET_PEPPER', 'JALAPENO_PEPPER']` |
| `TC3-01` | Hard | Pick 1 jalapeno pepper, then 1 serrano pepper, and 1 sweet pepper last. | `ACCEPT` | `['JALAPENO_PEPPER', 'SERRANO_PEPPER', 'SWEET_PEPPER']` |
| `TC3-02` | Hard | Take one serrano pepper, one jalapeno pepper, and 2 sweet pepper. | `ACCEPT` | `['SERRANO_PEPPER', 'JALAPENO_PEPPER', 'SWEET_PEPPER', 'SWEET_PEPPER']` |
| `TC3-03` | Hard | Sort 3 sweet peppers first, then 1 serrano peppers, and 1 jalapeno pepper. | `ACCEPT` | `['SWEET_PEPPER', 'SWEET_PEPPER', 'SWEET_PEPPER', 'SERRANO_PEPPER', 'JALAPENO_PEPPER']` |

### Synthetic onboarding scenarios (9 test cases — non-scientific familiarization only)

> **Important:** The synthetic scenarios below were **not** included in the scientific evaluation or reported research findings. They are bundled solely so users reproducing the framework can inspect the system architecture, `ACCEPT`/`REJECT` validation logic, and planning pipeline without needing physical DOFBOT hardware or active servos.

The synthetic JSON dataset (`chili_pepper_detect_dummy_test_cases.json`) contains nine sample instructions, each paired with reference ground truth (`expected_decision`, `expected_pick_sequence`, and rejection condition) and five frames of synthetic YOLO-format detections (raw class, operational class, confidence percentage, center coordinates, bounding box, and roll angle).

| Case | Difficulty | Synthetic onboarding instruction | Expected decision | Expected pick sequence / Rejection condition |
| :--- | :--- | :--- | :--- | :--- |
| `TC1-01` | Easy | Pick 1 serrano pepper. | `ACCEPT` | `['SERRANO_PEPPER']` |
| `TC1-02` | Easy | Take one sweet pepper. | `ACCEPT` | `['SWEET_PEPPER']` |
| `TC1-03` | Easy | Select a jalapeno pepper. | `REJECT` | `[]` (Insufficient `JALAPENO_PEPPER` available in scene) |
| `TC2-01` | Medium | Sort one jalapeno pepper and one sweet pepper. | `ACCEPT` | `['JALAPENO_PEPPER', 'SWEET_PEPPER']` |
| `TC2-02` | Medium | Pick 1 serrano pepper first, then 2 sweet peppers. | `ACCEPT` | `['SERRANO_PEPPER', 'SWEET_PEPPER', 'SWEET_PEPPER']` |
| `TC2-03` | Medium | Take 2 jalapeno peppers and one serrano pepper. | `REJECT` | `[]` (Insufficient `JALAPENO_PEPPER` count available in scene) |
| `TC3-01` | Hard | Pick 1 sweet pepper, then 1 jalapeno pepper, and 1 serrano pepper last. | `ACCEPT` | `['SWEET_PEPPER', 'JALAPENO_PEPPER', 'SERRANO_PEPPER']` |
| `TC3-02` | Hard | Take one sweet pepper, one serrano pepper, and 2 jalapeno peppers. | `ACCEPT` | `['SWEET_PEPPER', 'SERRANO_PEPPER', 'JALAPENO_PEPPER', 'JALAPENO_PEPPER']` |
| `TC3-03` | Hard | Sort 3 serrano peppers first, then 1 jalapeno pepper, and 1 sweet pepper. | `REJECT` | `[]` (Insufficient `SERRANO_PEPPER` count available in scene) |

The rejection cases (`TC1-03`, `TC2-03`, `TC3-03`) illustrate insufficient object availability checks without moving hardware.

### Evaluation protocol

| Experiment | Cases per model | Models | Planned runs | Usage |
| :--- | :---: | :---: | :---: | :--- |
| Real-world robotic evaluation (`_T9` benchmark) | 9 | 3 | 27 | **Primary scientific study evaluation** |
| Synthetic task-planning scenarios | 9 | 3 | 27 | **Optional hardware-free onboarding only (not in paper)** |

Maintain consistent scenes, lighting, camera calibration, and configurations across models during real-world experiments.

### Performance metrics

| Category | Recorded measurements |
| :--- | :--- |
| Decision and planning | Decision match, ordered sequence match, planned actions and picks |
| Response reliability | JSON validity, fallback usage, raw response and validated plan |
| Computational efficiency | Pipeline timing (`T1-T0`, `T2-T1`, `T3-T2`, `T3-T0`), Ollama durations, prompt/completion tokens, tokens per second |
| Robotic execution | Motion status, step duration, IK solution status, FK position error and verification |
| Human evaluation | Optional binary success score (`1` or `0`) |

Summary reports aggregate decision accuracy, sequence accuracy, JSON validity, fallback rate, user evaluation pass rate, token statistics, and latency statistics including the 95th percentile of `T1-T0`.

Interpret sequence matching according to the data source: real mode records full physical execution outcomes, whereas dummy mode only simulates planning decisions. Report fallback-assisted results separately when assessing standalone LLM performance. A missing human evaluation is not evidence of task failure, even if the summary uses zero as its default aggregate value.

## Experimental Outputs

```text
chili_pepper_detect_exp_logs/
├── llama_chili_pepper_detect_exp_logs/
│   └── llama_only_nine_test_cases/          # Manually curated 9-case benchmark files
├── gemma_chili_pepper_detect_exp_logs/
│   └── gemma_only_nine_test_cases/          # Manually curated 9-case benchmark files
└── qwen_chili_pepper_detect_exp_logs/
    └── qwen_only_nine_test_cases/           # Manually curated 9-case benchmark files
```

### Runtime logs vs. manually curated `*_only_nine_test_cases/` subsets

During execution, the controller script automatically writes cumulative run logs to the root of each model's log folder (`<model>_command_runs.csv`, `<model>_action_steps.csv`, `<model>_llm_responses.csv`, `<model>_summary_metrics.csv`, `<model>_full_telemetry.jsonl`, and `<model>_runs.csv`).

The `*_only_nine_test_cases/` subdirectories (containing `*_command_runs_T9.csv`, `*_action_steps_T9.csv`, and `*_llm_responses_T9.csv`) are **not automatically generated by the controller code**; they were **manually curated and prepared by the authors** after data collection to isolate the canonical 9 real-world benchmark test cases (`TC1-01` through `TC3-03`) from exploratory or auxiliary runs for downstream table and figure generation (`chili_pepper_detect_figures_tables_analysis.ipynb`).

For example, Qwen outputs under `chili_pepper_detect_exp_logs/qwen_chili_pepper_detect_exp_logs/` are structured as follows:

| Output | Source | Contents |
| :--- | :--- | :--- |
| `qwen_command_runs.csv` | Auto-generated by controller | Cumulative command-level experiment records |
| `qwen_action_steps.csv` | Auto-generated by controller | Cumulative robotic execution step records |
| `qwen_llm_responses.csv` | Auto-generated by controller | Cumulative LLM responses, scene summaries, and validated plans |
| `qwen_summary_metrics.csv` | Auto-generated by controller | Aggregated performance metrics |
| `qwen_full_telemetry.jsonl` | Auto-generated by controller | Detailed run telemetry |
| `qwen_runs.csv` | Auto-generated by controller | Model-specific run records |
| `qwen_only_nine_test_cases/qwen_command_runs_T9.csv` | Manually curated by authors | Canonical 9-test-case command records |
| `qwen_only_nine_test_cases/qwen_action_steps_T9.csv` | Manually curated by authors | Canonical 9-test-case execution step records |
| `qwen_only_nine_test_cases/qwen_llm_responses_T9.csv` | Manually curated by authors | Canonical 9-test-case LLM response records |

Repeated sessions using the same model family append to or share the same output directory; archive previous results or configure a new output root for independent experiment repetitions.

## Limitations and Safety

* Synthetic tests are provided strictly for hardware-free software onboarding; they bypass actual YOLO inference and physical manipulation and cannot establish detector precision, recall, mAP, or physical grasp success.
* The system uses RGB-based workspace estimation and depends on the calibration and geometry of the experimental setup.
* Physical manipulation may be affected by reachability, object geometry, adjacent objects, gripper contact, and servo limitations.
* Model tags and runtime metadata must be checked against the actual Ollama installation.
* The software stop and torque-disable controls are not a substitute for an independent physical emergency stop.
* End-to-end hardware validation and experimental performance claims are not established by this README.

## Future Work

Future research will investigate context-aware conversational memory to extend the current independent instruction-based framework toward multi-turn human–robot interaction, alongside 3D spatial localization benchmarking, edge-versus-workstation LLM evaluations, vision-based tray verification and placement retries, full 0–180° DOFBOT joint motion coverage, and mobile agricultural manipulation. Potential conversational capabilities include resolving references to previously mentioned objects, interpreting follow-up instructions, accommodating task corrections, and coordinating sequential tasks across conversational turns.

A proposed extension is optional, bounded conversation history for interactive custom prompts, with explicit reset controls and a separate evaluation protocol. Independent real-world evaluation batches would remain stateless to preserve the existing experimental methodology. Historical dialogue would provide linguistic context only; current visual observations and robot state would remain authoritative for physical task validation and execution. Previously observed objects or previously accepted plans must not authorize new motion without current validation.

Future comparative experiments could investigate stateless versus stateful local LLM-based planning using context resolution accuracy, multi-turn task success, correction accuracy, stale-context errors, inference latency, token consumption, computational resource utilization, and execution safety. Furthermore, because the three evaluated local models (`llama3.2-vision:11b`, `gemma4:12b`, and `qwen3.5:9b`) are inherently multimodal architectures supporting both text and visual inputs, future work will directly benchmark their text-only reasoning against their native vision-language (VLM) capabilities across three perception-and-planning configurations: (1) the current structured-summary pipeline where YOLO extracts scene metadata (`YOLO_VISION_SUMMARY`) for text-only inference, (2) end-to-end multimodal VLM pipelines where the models directly perceive raw RGB camera frames to perform object identification, spatial grounding, and task planning without an external detector, and (3) YOLO-augmented VLM pipelines where raw visual frames are combined with YOLO bounding-box overlays and structured detection priors to evaluate trade-offs in visual grounding accuracy, hallucination mitigation, inference latency, token overhead, and VRAM/compute utilization. These capabilities and evaluations are proposed research directions, not implemented or validated features of **v1**.

## Citation and License

Publication and citation details will be added when available.
