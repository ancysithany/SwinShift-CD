# SwinShift-CD

**SwinShift-CD** is a Change Detection model that unleashes the power of **Swin Transformers** (Tiny, Small, and Base) combined with a ResNet-based detail capture mechanism to achieve state-of-the-art performance in change detection tasks. This project builds upon the architecture of ChangeViT but replaces the plain Vision Transformer with the more efficient and effective Swin Transformer.

## Key Features
- **Swin Transformer Backbone**: Leverages hierachical feature learning from Swin Transformers (Tiny, Small, Base).
- **Detail Capture**: Integrated ResNet18 encoder to capture fine-grained spatial details.
- **Flexible & Scalable**: Supports multiple model sizes to balance performance and computational cost.

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Dataset Preparation

This project is configured to use the **LEVIR-CD** dataset.

1. Download the [LEVIR-CD](https://github.com/justchenhao/LEVIR) dataset.
2. Crop each image in the dataset into 256x256 patches.
3. Organize the dataset into the following structure:

```
LEVIR
    ├─Train
        ├─A          # Pre-change images (jpg/png)
        ├─B          # Post-change images (jpg/png)
        └─label      # Ground truth masks (jpg/png)
    ├─Val
        ├─A 
        ├─B
        └─label
    ├─Test
        ├─A
        ├─B
        └─label
```

## Checkpoints
Download the pre-trained Swin Transformer weights corresponding to your chosen model size from [timm](https://github.com/rwightman/pytorch-image-models) or [official Swin Transformer repository](https://github.com/microsoft/Swin-Transformer) and place them in the `checkpoints` folder if not automatically downloaded.

## Usage

### Training

To train the model, use `main.py`. You can select the model type (`tiny`, `small`, `base`) and adjust hyperparameters.

```bash
# Example: Train Swin-Small on LEVIR dataset
python main.py --file_root LEVIR --max_steps 80000 --model_type small --batch_size 16 --lr 2e-4 --gpu_id 0
```

### Inference / Evaluation

To evaluate the trained model, use `eval.py`. Make sure to use the same `model_type` as used in training.

```bash
# Example: Evaluate Swin-Small on LEVIR dataset
python eval.py --file_root LEVIR --model_type small --batch_size 1 --gpu_id 0
```

## Acknowledgements

This repository is built upon:
- [ChangeViT: Unleashing Plain Vision Transformers for Change Detection](https://arxiv.org/pdf/2406.12847)


We thank the authors for their well-organized codebases.


```
