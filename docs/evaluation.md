# Evaluation

All results are reported by the original academic project, not independently reproduced.

![Test evaluation](../images/test-evaluation.png)

![Loss curves](../images/loss-curve.png)

## Integrated demonstration

- Good posture: present, good posture, no warning.

![Good posture](../images/good-posture-test.png)

- Poor posture: present, poor posture, warning after five seconds.

![Poor posture](../images/poor-posture-test.png)

- Empty workspace: not present, posture skipped, timer reset, no warning.

![Empty workspace](../images/empty-workspace-test.png)

## Limitations

The accuracy and AUC refer to the presence classifier, not posture classification or the complete pipeline. The report describes separate frame splits but does not establish person-level or video-level independence, so generalization to unseen users is not established. No quantitative end-to-end posture accuracy, deployment latency or external validation is supplied. The original code, weights and dataset are unavailable in this package.
