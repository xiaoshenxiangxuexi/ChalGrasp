# ChalGrasp

**ChalGrasp: An RGB-D Grasp Detection Dataset for Challenging Objects**

## Dataset Overview

ChalGrasp is an RGB-D grasp detection dataset designed to investigate robotic grasp detection across diverse material properties, geometric structures, and scene configurations. In addition to conventional objects, ChalGrasp includes challenging transparent, textureless, and deformable objects that may compromise RGB-D observation reliability or complicate grasp configuration prediction.

The dataset contains 887 RGB-D samples involving 281 objects, with an image resolution of 640 × 480 pixels. It comprises 727 single-object samples and 160 multi-object samples. All samples are manually annotated with oriented grasp rectangles in the Cornell annotation format.

## Dataset Composition

| Object Category | Samples | Proportion (%) |
|:---|---:|---:|
| Conventional | 389 | 53.5 |
| Textureless (transparent) | 138 | 19.0 |
| Textureless (opaque) | 167 | 23.0 |
| Deformable | 33 | 4.5 |
| Single-object subtotal | 727 | 100.0 |
| Multi-object scenes | 160 | — |
| **Total** | **887** | — |

Challenging objects account for 46.5% of the single-object samples. The multi-object samples further extend the dataset to scenes involving multiple objects with diverse appearances, material properties, and spatial arrangements.

## Dataset Download

The ChalGrasp dataset and corresponding grasp annotations are available at:

- **Baidu Netdisk:** [Download ChalGrasp]([https://pan.baidu.com/s/1BAQ7syO0kUy_GcofIicRfg](https://pan.baidu.com/s/1lTaxTIVOLFySwUIElsOW7w?pwd=1111))
- **Extraction Code:** `1111`

## Robotic Grasping Demonstrations

The following videos demonstrate the real-world robotic grasping experiments presented in our paper. During the experiments, the robot's motion speed was deliberately reduced to ensure safe and reliable operation in the laboratory environment. The video playback has been accelerated for clearer observation of the grasping and manipulation processes.

### Demonstration 1

https://github.com/user-attachments/assets/f253d11d-cab7-4d18-9216-338794841556

### Demonstration 2

https://github.com/user-attachments/assets/3f598b87-74ca-4568-ae85-c4880c84b036

## Related Paper

**Edge-guided Cross-modal Corrective Fusion for Grasping Detection**
