# Design and training methodology

Workspace frames were grouped into present (good posture, poor posture and transitioning) and not present (empty workspace). Separate training, validation and test folders were used. Class weights addressed class imbalance.

Five pretrained architectures were compared: EfficientNetB0, EfficientNetV2B0, MobileNetV2, MobileNetV3Small and NASNetMobile. Images were resized to 224 × 224. Each model used a frozen convolutional base, global average pooling, dropout and a dense sigmoid output. Training used Adam and binary cross-entropy.

The selected EfficientNetB0 model gates the team posture classifier. A posture threshold of 0.6 was selected experimentally; prolonged poor posture triggers a warning after five seconds. An empty workspace resets the timer and skips posture inference.

![Model comparison](../images/model-comparison.png)

References: Tan and Le, EfficientNet (ICML 2019); Sandler et al., MobileNetV2 (CVPR 2018); Howard et al., MobileNetV3 (ICCV 2019); Zoph et al., NASNet (CVPR 2018).
