# Depth-Based Object Detection on RTOS for Warehouse Environments

This repository contains my cleaned and documented version of a team project
for real-time object detection and classification in a warehouse scenario
using a depth sensor on an RTOS-based platform.

## Features

- Depth-based object detection and classification pipeline
- Designed for embedded / RTOS execution
- Configurable via `data/data.yaml`
- Modular structure under `src/` for easy adaptation

## Project Structure

- `src/main.py` — entry point (demo / training / inference, depending on mode)
- `data/data.yaml` — dataset and class configuration
- `data/` — expected locations for `train/`, `valid/`, `test/` data (not included)
- `docs/` — report and presentation from the project
- `scripts/` — (optional) helper scripts for running experiments
- `runs/` — local training outputs (ignored in git)

## My Contributions

In this project, I worked on:

- Designing and implementing the depth-based detection pipeline
- Integrating model execution with RTOS constraints
- Optimizing data handling and documentation

This repository reflects my maintained and refactored version of the project.

## Getting Started

```bash
git clone https://github.com/UmamaheshManubolu/warehouse-depth-rtos-object-detection.git
cd warehouse-depth-rtos-object-detection
pip install -r requirements.txt

# Place your dataset under data/train, data/valid, data/test as defined in data/data.yaml
python -m src.main
