# Ergonomic Workspace Posture Monitor

A two-stage computer vision system for workspace occupancy detection and sitting posture assessment, developed as a collaborative machine learning project at Abu Dhabi University.

**Repository status:** Documentation and original experimental evidence. Original notebooks, application source, datasets and trained weights were not supplied for this release. This repository is not currently executable.

## Overview

The system first detects whether a person is present, then evaluates posture only when the workspace is occupied. A warning is generated when poor posture persists for five seconds. A Gradio interface displays predictions, confidence scores, duration and warning status.

```mermaid
flowchart TD
    A[Workspace video frame] --> B[EfficientNetB0 presence classifier]
    B --> C{Person present?}
    C -->|No| D[Reset timer / No warning]
    C -->|Yes| E[Team posture classifier]
    E --> F{Poor posture at threshold 0.6?}
    F -->|No| D
    F -->|Yes| G[Track poor posture duration]
    G --> H{At least 5 seconds?}
    H -->|Yes| I[Prolonged poor posture warning]
    H -->|No| J[No warning yet]
```

## Technologies

Python, TensorFlow/Keras, transfer learning, CNNs, OpenCV and Gradio.

## Individual contribution — Syeda Aafiya Fathima

- Prepared the binary presence dataset and evaluated five pretrained CNN architectures.
- Selected EfficientNetB0 using held-out test metrics and the importance of presence recall.
- Integrated the presence model with the team-developed posture classifier.
- Tuned the posture decision threshold and developed the Gradio demonstration interface.

## Presence classifier performance

Reported held-out frame test results (not end-to-end posture accuracy):

| Metric | EfficientNetB0 |
|---|---:|
| Accuracy | 99.68% |
| Precision (present) | 100% |
| Recall (present) | 99.58% |
| ROC AUC | 99.92% |
| Test frames | 1,236 |

The reported confusion matrix contains 282 true negatives, 0 false positives, 4 false negatives and 950 true positives.

![Training and validation accuracy](images/accuracy-curve.png)

![ROC curve](images/roc-curve.png)

## Demonstration

![Gradio interface](images/gradio-interface.png)

Three reported combined-system tests covered good posture, prolonged poor posture and an empty workspace. See [evaluation notes](docs/evaluation.md) for screenshots and limitations.

## Documentation

- [Design and training methodology](docs/methodology.md)
- [Evaluation and demonstration](docs/evaluation.md)
- [Reproduction requirements](docs/reproduction.md)
- [Reported metrics](results/presence_metrics.csv)

## Credits

Collaborative academic project: Syeda Aafiya Fathima and Ramsha Ahmed. Posture classification was developed by the team. Results and images are drawn from the supplied individual project report. No license is granted by this package; obtain collaborator permission before public distribution.
