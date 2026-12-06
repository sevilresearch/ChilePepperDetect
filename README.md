# ChiliPepperDetect

### An Edge-to-Fog Autonomous Robotic Pepper Sorting Framework Using YOLO and Local Large Language Models

![Python](https://img.shields.io/badge/Python-3-blue) ![YOLO](https://img.shields.io/badge/YOLO-ONNX-green) ![Ollama](https://img.shields.io/badge/LLM-Ollama-orange) ![DOFBOT](https://img.shields.io/badge/Robotics-DOFBOT-red) ![Version](https://img.shields.io/badge/Version-5.1-blue)

## Overview

**ChiliPepperDetect** is a research-oriented robotic sorting framework that integrates computer vision, local large language models (LLMs), natural-language task planning, and robotic manipulation. The framework uses a YOLO ONNX object detection model to identify peppers and a Yahboom DOFBOT manipulator to perform class-specific pick-and-place operations.

The edge-to-fog architecture separates robotic perception and execution from local language-model inference through an Ollama server. The system is designed to operate over a local network without cloud-based inference or paid LLM APIs, provided the required models and software have been installed beforehand.

Version 5.1 supports both real-world robotic experiments and synthetic task-planning experiments, enabling controlled comparisons of local language models while keeping physical and synthetic experimental results separate.

Version 5.1 also provides dynamic, skill-specific interface responses for motion commands, object counts, robot status, and conversational custom prompts. Each instruction is processed independently, without persistent conversation history.

## Table of Contents

- [Key Features](#key-features)  
- [System Architecture](#system-architecture)  
- [Supported Skills and Dynamic Interface](#supported-skills-and-dynamic-interface)  
- [Object Classes](#object-classes)  
- [Supported Local Language Models](#supported-local-language-models)  
- [Repository Structure](#repository-structure)  
- [Installation and Configuration](#installation-and-configuration)  
- [Running the Framework](#running-the-framework)  
- [Experimental Evaluation](#experimental-evaluation)  
- [Experimental Outputs](#experimental-outputs)  
- [Limitations and Safety](#limitations-and-safety)  
- [Future Work](#future-work)  
- [Citation and License](#citation-and-license)

## Key Features

- YOLO-based pepper detection using an ONNX model.  
- Five-frame consensus filtering with a minimum of three detection votes and a 45-pixel matching radius.  
- CIELAB color-space and central image moment-based object orientation estimation.  
- Pixel-to-workspace coordinate transformation with radial compensation.  
- Spatial reasoning using a 3 × 3 image grid, object identifiers, and workspace distances.  
- Natural-language interpretation and structured task planning using local LLMs.  
- ACCEPT/REJECT decisions, object availability checks, and motion-plan validation.  
- Inverse kinematics (IK), forward kinematics (FK), and gripper roll compensation.  
- Sequential multi-object sorting and live re-detection between consecutive picks of the same class.  
- Interactive Jupyter controller with camera visualization, planning traces, binary user evaluation, and stop controls.  
- Dynamic task-specific result cards and read-only information requests without servo initialization.  
- Stateless custom natural-language prompts with current-scene grounding.  
- External JSON-based synthetic detection scenarios.  
- Model-specific and data-source-specific CSV, JSONL, and image outputs.

## System Architecture

```
flowchart TD
    A[Real camera frames] --> B[YOLO ONNX inference]
    C[External synthetic JSON] --> D[Per-frame detections]
    B --> D
    D --> E[Five-frame consensus]
    E --> F[Scene enrichment and spatial representation]
    F --> G[YOLO vision summary]
    H[Natural-language instruction] --> I[Local LLM via Ollama]
    G --> I
    R[Current robot state] --> I
    I --> J[Plan validation and normalization]
    J --> K{Decision}
    K -->|REJECT| L[Rejection reason]
    K -->|ACCEPT| M{Contains motion skills?}
    M -->|No| Q[Read-only information response]
    M -->|Yes| S{Data source}
    S -->|Real| N[IK/FK and robotic motion]
    S -->|Dummy| O[Planned sequence evaluation]
    L --> U[Dynamic result card]
    Q --> U
    N --> U
    O --> U
    U --> P[Experimental telemetry]
```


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
| :---- | :---- | :---- |
| `PICK_AND_PLACE` | 3\. Step Motion Plan | Class-specific sorting and sequential picks |
| `HOVER_HOLD` | 3\. Step Motion Plan | Hover above a specified tray |
| `RETURN_HOME` | 3\. Step Motion Plan | Return to the configured home pose |
| `COUNT_OBJECTS` | 3\. Object Count Summary | Total detected peppers and counts by operational class |
| `REPORT_STATUS` | 3\. Robot Status Report | Current tracked controller state |
| `CHAT_RESPONSE` | 3\. Chat Response | Validated message generated for the current instruction |

Multiple information skills can use **3\. Information Responses**; mixed motion and information plans can display **3\. Motion and Information Results** after execution. Rejected commands display their reason in **3\. Command Rejected**. Planning errors can display **3\. Command Error**.

Information-only plans bypass servo initialization and physical motion execution. This does not disable real-mode startup motion or replace hardware safety procedures. Counts are derived from the consensus scene, not estimated by the LLM. Status reports reflect tracked software state, including holding status, torque state, stop flags, position uncertainty, and completed sorting counts; they are not independent physical sensor measurements.

### Custom prompts and conversational responses

In real mode, **Run Custom Prompt** accepts a new natural-language instruction or conversational question through the same planning and validation pipeline as predefined prompts. The planner selects an appropriate supported skill. For example:

| Example instruction | Intended response |
| :---- | :---- |
| Pick one serrano pepper. | Motion plan, subject to availability and validation |
| How many peppers are there? | Total count and Jalapeno, Serrano, and Sweet Pepper breakdown |
| What is the robot's current status? | Controller status report |
| Hello, what can you do? | Conversational response |

An illustrative count card (not a measured result):

```
3. Object Count Summary
Total peppers detected: 6
Jalapeno: 2
Serrano: 3
Sweet pepper: 1
```

Chat responses are dynamic, not fixed greetings. Each request is independent: previous user messages and assistant responses are not included in subsequent Ollama requests. The `keep_alive` setting retains the loaded model, not conversational memory. References such as "pick two of them" cannot reliably be resolved from earlier turns. Use self-contained instructions in V5.1. Arbitrary custom prompts are disabled in dummy mode because each synthetic test has its own predefined scene.

## Object Classes

The detection model distinguishes five raw classes, which are mapped to three operational sorting classes.

| YOLO class name | Operational class | Destination |
| :---- | :---- | :---- |
| `jalapeno_chili_pepper` | `JALAPENO_PEPPER` | `JALAPENO_PEPPER_TRAY` |
| `serrano_chili_pepper` | `SERRANO_PEPPER` | `SERRANO_PEPPER_TRAY` |
| `yellow_sweet_pepper` | `SWEET_PEPPER` | `SWEET_PEPPER_TRAY` |
| `orange_sweet_pepper` | `SWEET_PEPPER` | `SWEET_PEPPER_TRAY` |
| `red_sweet_pepper` | `SWEET_PEPPER` | `SWEET_PEPPER_TRAY` |

The visualization uses dark green for Jalapeno, light green for Serrano, and orange for Sweet Pepper.

## Supported Local Language Models

| Model identifier | Model family | Configured Ollama version metadata |
| :---- | :---- | :---- |
| `llama3.2-vision:11b` | `llama` | `0.24.0` |
| `gemma4:12b` | `gemma` | `0.40.19` |
| `qwen3.5:9b` | `qwen` | `0.40.19` |

These identifiers and version values reflect the experiment configuration in the source code, not independently verified compatibility requirements. The runtime version variable records metadata; it does not install, detect, or switch the actual Ollama server version. Verify the running server and installed model tags before collecting results.

One active model is selected per session to prevent experimental output mixing. Qwen is the default in V5.1.

## Repository Structure

```
ChiliPepperDetect/
├── README.md
├── ChiliPepperDetect_v5_1.ipynb
├── ChiliPepperDetect_v5_1.py
├── chili_pepper_detect_sentences.txt
├── chili_pepper_detect_dummy_test_cases.json
├── best_overall.onnx                 # Required for real-mode detection
├── robot_config.json                 # Optional robot-specific configuration
├── calibration_data.npz              # Optional camera calibration data
└── chili_pepper_detect_exp_logs/      # Generated outputs
```

The ONNX model and optional calibration/configuration files must be supplied separately if they are not included in the repository. Embedded robot defaults are available but must be verified for the physical setup.

## Installation and Configuration

### Requirements

- Python 3 environment with JupyterLab or Jupyter Notebook for the interactive controller.  
- Local Ollama server with the selected model already available.  
- For real mode: DOFBOT manipulator, compatible `Arm_Lib` SDK, RGB camera, trained ONNX model, and a calibrated workspace.  
- For dummy mode: no physical robot, camera, or YOLO model is required for the synthetic planning pipeline.

### Python dependencies

```sh
python -m pip install numpy requests opencv-python ipywidgets ipython jupyterlab ultralytics onnx onnxruntime
```

Install the hardware-specific `Arm_Lib` SDK separately using the appropriate DOFBOT setup procedure. The dependency versions are not pinned in V5.1; record the versions used for reproducible experiments.

### Ollama configuration

Set the local server address if it differs from the configured default (`http://192.168.2.1:11434`). For example, when Ollama runs on the same computer:

```sh
export DOFBOT_OLLAMA_URL=http://127.0.0.1:11434
```

Check the server's available model tags and actual runtime version before running an experiment. The selected model must match `ACTIVE_MODEL` exactly.

### Main configuration

Edit the configuration section in the notebook or Python source:

```py
ACTIVE_MODEL: str = "qwen3.5:9b"
USE_DUMMY_DATA: bool = False
```

&nbsp;

| Environment variable | Default | Purpose |
| :---- | :---- | :---- |
| `DOFBOT_OLLAMA_URL` | `http://192.168.2.1:11434` | Local Ollama endpoint |
| `OLLAMA_RUNTIME_VERSION` | Model-dependent | Runtime version metadata override |
| `DOFBOT_CAM_INDEX` | `0` | Camera index |
| `DOFBOT_YOLO_MODEL` | `best_overall.onnx` | Detection model path |
| `DOFBOT_YOLO_CONF` | `0.45` | Detection confidence threshold |
| `DOFBOT_ROBOT_CFG` | `robot_config.json` | Robot configuration path |
| `DOFBOT_CALIB_PATH` | `calibration_data.npz` | Camera calibration path |
| `DOFBOT_SENTENCES_TXT` | `chili_pepper_detect_sentences.txt` | Real test instructions |
| `DOFBOT_DUMMY_CASES` | `chili_pepper_detect_dummy_test_cases.json` | Synthetic test dataset |
| `CHILI_PEPPER_DETECT_LOG_DIR` | `chili_pepper_detect_exp_logs` | Output root directory |

## Running the Framework

### Recommended: Jupyter controller

Start JupyterLab from the project directory:

```sh
jupyter lab
```

Open `ChiliPepperDetect_v5_1.ipynb`, select the active model and data source in the main code cell, and run that cell. The notebook also includes auxiliary ONNX metadata inspection cells; these are not required for running the dummy experiments.

Use **Run Selected Prompt** to execute a predefined test case. In real mode, **Run Custom Prompt** also supports custom natural-language instructions. Dummy mode uses predefined scenes and does not support arbitrary custom commands or live camera streaming.

Restart the kernel after changing the active model or data source.

### Dummy mode (recommended for initial software testing)

```py
ACTIVE_MODEL: str = "qwen3.5:9b"
USE_DUMMY_DATA: bool = True
```

The configuration automatically disables camera acquisition and physical hardware execution. Synthetic detections enter the same consensus and scene enrichment functions used by the real pipeline. The LLM remains active, and accepted plans are evaluated without moving the robot.

### Real mode

```py
ACTIVE_MODEL: str = "qwen3.5:9b"
USE_DUMMY_DATA: bool = False
```

**Safety:** Real mode enables physical hardware by default and may move the robot to its standby pose at startup. Verify the workspace, calibration, servo limits, gripper settings, and emergency stop arrangements before running the controller.

### Batch execution

After configuring the Python source, a batch can be launched explicitly from the project directory:

```py
from ChiliPepperDetect_v5_1 import start_chili_pepper_detect_controller

start_chili_pepper_detect_controller(auto_run_batch=True)
```

The batch runner selects the TXT or JSON dataset according to `USE_DUMMY_DATA`. For real-world experiments with different scenes per instruction, arrange and verify each scene before executing its corresponding test; use individual prompt execution if manual scene changes are needed.

## Experimental Evaluation

### Experimental design: independent instruction evaluation

The framework deliberately adopts stateless task planning. Each instruction is evaluated independently using the current visual scene and robot state, without prior conversational interactions. The test cases increase in complexity from single-object requests to multi-object and ordered sorting instructions. This design reduces cross-test interference and supports controlled comparisons of instruction understanding, quantity reasoning, decision accuracy, sequence planning, latency, and token consumption across the three local models.

Stateless evaluation does not by itself guarantee identical outputs or experimental conditions. Keep scenes, software settings, hardware conditions, and measurement procedures consistent, and record runtime differences and fallback usage. Multi-turn dialogue and context-dependent task correction are outside the present evaluation scope.

### Real-world robotic experiments

The supplied TXT file contains nine natural-language instructions in the format:

```
case_id|paraphrase_idx|instruction
```

The source code defines expected decisions and ordered class sequences for these exact instructions. All nine real cases are expected to be accepted when the required peppers are available. Update the ground truth mappings if the real instructions change.

| Case | Difficulty | Real instruction (as supplied) |
| :---- | :---- | :---- |
| TC1-01 | Easy | Pick 1 jalapeno pepper. |
| TC1-02 | Easy | Take one serrano pepper. |
| TC1-03 | Easy | Select a sweet pepper. |
| TC2-01 | Medium | Sort one sweet pepper and one serrano pepper. |
| TC2-02 | Medium | Pick 1 jalapeno pepper first, then 2 serrano peppers. |
| TC2-03 | Medium | Take 2 sweet peppers, one jalapeno pepper. |
| TC3-01 | Hard | Pick 1 jalapeno pepper, then 1 serrano pepper, and 1 sweet pepper last. |
| TC3-02 | Hard | Take one serrano pepper, one jalapeno pepper, and 2 sweet pepper. |
| TC3-03 | Hard | Sort 3 sweet peppers first, then 1 serrano peppers, and 1 jalapeno pepper. |

### Synthetic task-planning experiments

The external JSON dataset contains nine different instructions, each with independent ground truth and five frames of synthetic YOLO-format detections. Each detection includes the raw class, operational class, confidence percentage, center coordinates, bounding box, and roll angle.

The synthetic confidence scores and roll angles are predefined, not measured by a detector. Ground truth is used for evaluation rather than supplied to the LLM as the expected answer.

| Case | Difficulty | Synthetic instruction | Expected decision |
| :---- | :---- | :---- | :---- |
| TC1-01 | Easy | Pick 1 serrano pepper. | ACCEPT |
| TC1-02 | Easy | Take one sweet pepper. | ACCEPT |
| TC1-03 | Easy | Select a jalapeno pepper. | REJECT |
| TC2-01 | Medium | Sort one jalapeno pepper and one sweet pepper. | ACCEPT |
| TC2-02 | Medium | Pick 1 serrano pepper first, then 2 sweet peppers. | ACCEPT |
| TC2-03 | Medium | Take 2 jalapeno peppers and one serrano pepper. | REJECT |
| TC3-01 | Hard | Pick 1 sweet pepper, then 1 jalapeno pepper, and 1 serrano pepper last. | ACCEPT |
| TC3-02 | Hard | Take one sweet pepper, one serrano pepper, and 2 jalapeno peppers. | ACCEPT |
| TC3-03 | Hard | Sort 3 serrano peppers first, then 1 jalapeno pepper, and 1 sweet pepper. | REJECT |

The rejection cases test insufficient object availability. Each difficulty level contains two acceptance cases and one rejection case.

### Evaluation protocol

| Experiment | Cases per model | Models | Planned runs |
| :---- | ----: | ----: | ----: |
| Real-world robotic evaluation | 9 | 3 | 27 |
| Synthetic task-planning evaluation | 9 | 3 | 27 |
| Total | 18 | 3 | 54 |

These are planned run counts, not reported experimental results. Maintain consistent scenes and configurations across models within each experiment type.

### Performance metrics

| Category | Recorded measurements |
| :---- | :---- |
| Decision and planning | Decision match, ordered sequence match, planned actions and picks |
| Response reliability | JSON validity, fallback usage, raw response and validated plan |
| Computational efficiency | Pipeline timing, Ollama durations, prompt/completion tokens, tokens per second |
| Robotic execution | Motion status, step duration, IK solution status, FK position error and verification |
| Human evaluation | Optional binary success score (1 or 0\) |

Summary reports aggregate decision accuracy, sequence accuracy, JSON validity, fallback rate, user evaluation pass rate, token statistics, and latency statistics including the 95th percentile of T1–T0.

Interpret sequence matching according to the data source: dummy mode evaluates the planned sequence, whereas real mode records execution-related outcomes. Report fallback-assisted results separately when assessing standalone LLM performance. A missing human evaluation is not evidence of task failure, even if the summary uses zero as its default aggregate value.

## Experimental Outputs

```
chili_pepper_detect_exp_logs/
├── llama/
│   ├── real/
│   └── dummy/
├── gemma/
│   ├── real/
│   └── dummy/
└── qwen/
    ├── real/
    └── dummy/
```

For example, Qwen dummy-mode outputs are stored under `qwen/dummy/`:

| Output | Contents |
| :---- | :---- |
| `qwen_chili_pepper_detect_command_runs.csv` | Command-level experiment records |
| `qwen_chili_pepper_detect_action_steps.csv` | Execution step records, when available |
| `qwen_chili_pepper_detect_llm_responses.csv` | LLM responses, scene summaries, and validated plans |
| `qwen_chili_pepper_detect_summary_metrics.csv` | Aggregated performance metrics |
| `qwen_chili_pepper_detect_full_telemetry.jsonl` | Detailed run telemetry |
| `qwen_runs.csv` | Model-specific run records |
| `qwen_stream_overlays/` | Saved annotated scene images |

Synthetic overlays are labeled as synthetic detections. Some execution-specific artifacts may be empty or absent in planning-only mode. Repeated sessions using the same model family and data source share the same output directory; archive previous results or configure a new output root for independent experiment repetitions.

## Limitations and Safety

- Synthetic tests bypass actual YOLO inference and physical manipulation. They cannot establish detector precision, recall, mAP, or physical grasp success.  
- The system uses RGB-based workspace estimation and depends on the calibration and geometry of the experimental setup.  
- Physical manipulation may be affected by reachability, object geometry, adjacent objects, gripper contact, and servo limitations.  
- Model tags and runtime metadata must be checked against the actual Ollama installation.  
- The software stop and torque-disable controls are not a substitute for an independent physical emergency stop.  
- End-to-end hardware validation and experimental performance claims are not established by this README.

## Future Work

Future research will investigate context-aware conversational memory to extend the current independent instruction-based framework toward multi-turn human–robot interaction. Potential capabilities include resolving references to previously mentioned objects, interpreting follow-up instructions, accommodating task corrections, and coordinating sequential tasks across conversational turns.

A proposed extension is optional, bounded conversation history for interactive custom prompts, with explicit reset controls and a separate evaluation protocol. Independent real and synthetic batches would remain stateless to preserve the existing experimental methodology. Historical dialogue would provide linguistic context only; current visual observations and robot state would remain authoritative for physical task validation and execution. Previously observed objects or previously accepted plans must not authorize new motion without current validation.

Future comparative experiments could investigate stateless versus stateful local LLM-based planning using context resolution accuracy, multi-turn task success, correction accuracy, stale-context errors, inference latency, token consumption, computational resource utilization, and execution safety. These capabilities and evaluations are proposed research directions, not implemented or validated features of V5.1.

## Citation and License

Publication and citation details will be added when available. No license has been specified in this draft; a repository license should be selected by the project authors before public distribution. Third-party models, libraries, and hardware SDKs remain subject to their respective licenses.
