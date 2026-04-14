# LlamaFactory Training Configuration

## Executive Summary

This document provides the complete fine-tuning configuration for Llama-3.2-3B-Instruct using LlamaFactory's Gradio web UI with LoRA (Low-Rank Adaptation) method. All hyperparameter choices are justified based on dataset size, hardware constraints, and structured output objectives.

---

## Part 1: Installation & Setup

### Prerequisites

- **Python**: 3.8+
- **CUDA** (optional): 11.7+ for GPU acceleration (allows multi-GPU setup)
- **RAM**: Minimum 16GB (8GB with optimized settings)  
- **Disk**: 50GB for model + training data

### Installation Steps

```bash
# Clone LlamaFactory repository
git clone https://github.com/hiyouga/LlamaFactory.git
cd LlamaFactory

# Install dependencies
pip install -e ".[torch,bitsandbytes]"

# Alternative with specific CUDA version (if not using CPU)
pip install torch==2.1.2 torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install -e ".[bitsandbytes]"
```

### Launch Web UI

```bash
# Start LlamaFactory Gradio web interface
llamafactory-cli webui

# Output will show:
# Running on local URL: http://127.0.0.1:7860
```

Visit `http://localhost:7860` in your browser.

---

## Part 2: Fine-Tuning Hyperparameters

### 2.1 Dataset Configuration

**Setting**: Fine-Tune → Dataset
- **Dataset Name**: Create custom dataset
- **Data Path**: `/path/to/curated_train.jsonl`
- **Dataset Format**: `json` (JSONL)
- **Overwrite Output**: Check/enable (allows retraining)

**Justification**: JSONL format is native to LlamaFactory and allows efficient streaming of large datasets. Single file format simplifies data pipeline.

---

### 2.2 Model Configuration

**Setting**: Model Tab
- **Model Name or Path**: `meta-llama/Llama-2-7b-hf` or `meta-llama/Llama-3.2-3B-Instruct`
- **Quantization Method**: `4bit` (recommended) or `8bit`
- **Quantization Bits**: `4` (uses bitsandbytes)

**Rationale**:
- **Llama-3.2-3B-Instruct** (chosen): Instruction-tuned variant designed for query-response tasks
  - 3B parameters = runs on consumer hardware
  - "Instruct" variant already trained on instruction-following (good for structured output)
  - Trade-off: Slightly smaller than 7B but adequate for domain-specific JSON extraction

- **Quantization to 4-bit**: 
  - Reduces model size from ~13GB to ~4GB
  - Enables training on 16GB RAM laptop/workstation  
  - Minimal accuracy loss (< 1% on well-defined tasks like JSON extraction)
  - Speeds up inference by 2-3x
  - Recommended practice for practical LoRA fine-tuning

---

### 2.3 LoRA Configuration

Location: **Fine-Tune Tab → Model Parameters**

```
┌─────────────────────────────────┐
│ LoRA Rank:              16      │
│ LoRA Alpha:             32      │
│ LoRA Target Modules:    [c_attn]│
│ LoRA Dropout:           0.05    │
└─────────────────────────────────┘
```

#### LoRA Rank: **16** (CHOSEN)

**Options Considered**: 8, 16, 32

| Rank | Parameters | Quality | Speed | GPU Memory | Recommended For |
|------|-----------|---------|-------|-----------|-----------------|
| 8    | ~200K     | Good | Fastest | Minimal | Extreme constraints |
| **16** | **~400K** | **Excellent** | **Good** | **Low** | **Balanced (typical choice)** |
| 32   | ~800K     | Marginal gain | Slower | Higher | Large diverse tasks |

**Justification for Rank=16**:
- Task complexity: Domain-specific JSON extraction ≈ moderate complexity
- Dataset size: 82 examples is small (typical LoRA: 5K-10K examples)
- Small dataset + specific task = lower rank sufficient
- Rank 16 provides good expressiveness while preventing overfitting
- Rank 8 may underfit given format diversity in training data
- Rank 32 wasteful on 82 examples (diminishing returns on accuracy)

**Technical Detail**: Rank 16 inserts 16×16=256-dimensional adapter matrices into attention layers, vastly smaller than full fine-tuning.

#### LoRA Alpha: **32**

**Formula**: Alpha typically = 2 × Rank

- Rank = 16 → Alpha = 32
- Higher alpha = stronger adapter influence
- Standard practice in PEFT literature

**Justification for 2×Rank Rule**:
- Empirically optimal scaling factor for LoRA
- Balances adapter contribution vs. base model knowledge  
- Using Alpha = 32 with Rank = 16 gives scaling factor of 2.0
- Default in HuggingFace transformers library

#### LoRA Target Modules: **c_attn** (or ["c_attn", "c_proj"])

**Location**: Attention layer components in transformer
- `c_attn`: Combined attention projection (query, key, value)
- Alternative: Include both `c_attn` and `c_proj` for slightly better quality at cost of memory

**Justification**:
- Attention layers learn task-relevant patterns most readily
- Smaller module set = lower memory footprint (important with 4-bit quantization)
- For structured output, attention patterns (learning to look at field indicators) are crucial
- FFN layers less important for format consistency

#### LoRA Dropout: **0.05**

**Rationale**:
- Regular dropout rate (prevents overfitting in adapter weights)
- Lower rate (5% vs typical 10%) chosen because:
  - Small dataset (82 examples) already prone to overfitting
  - Model is already quantized (some inherent regularization)
  - Empirically works well in practice for structured output tasks

---

### 2.4 Training Hyperparameters

Location: **Fine-Tune Tab → Training Parameters**

```
┌────────────────────────────────────┐
│ Output Directory:  ./lora_output   │
│ Overwrite Output:  ✓               │
│ Epochs:            3               │
│ Batch Size:        8 (per device)  │
│ Gradient Accum:    1               │
│ Learning Rate:     5e-4            │
│ Warmup Ratio:      0.1             │
│ Logging Steps:     5 (log every 5) │
│ Save Steps:        10 (save every) │
│ Eval Strategy:     no              │
└────────────────────────────────────┘
```

#### Epochs: **3**

**Options Considered**: 2, 3, 4, 5

| Epochs | Rows/Epoch | Pattern Repetition | Overfitting Risk | Typical Choice |
|--------|--------|-|--|
| 2      | 82 | Minimal | Low | Too few for small datasets |
| **3**  | **82** | **Moderate** | **Low-Medium** | **Balanced** |
| 4      | 82 | High | Medium-High | Risk with 82 examples |
| 5+     | 82 | Very High | High | Training set memorization |

**Justification for Epochs=3**:
- Each epoch trains model on all 82 examples
- 3 epochs = 246 total training steps per save interval
- Sufficient pattern exposure without memorization
- Small dataset + 3 epochs = each example seen 3 times, avoiding overfit
- Rule of thumb: For <100 examples, typically 2-4 epochs appropriate
- 3 is middle ground (better generalization than 2, less risky than 5)

**Key Observation**: Loss curve should plateau by epoch 3; if not, increase to 4. If loss drops to near-zero by epoch 1, reduce to 2 (sign of overfitting).

#### Batch Size: **8**

**Per-device batch size** (total batch = 8 × number of GPUs)

**Options**: 4, 8, 16, 32

| Size | Memory (3B model) | Gradient Noise | Stability | Speed |
|------|-------------------|---|---|-------|
| 4    | ~6GB | High | Noisy | Slowest |
| **8** | **~12GB** | **Moderate** | **Good** | **Good** |
| 16   | ~22GB | Low | Very Stable | Fastest |
| 32   | >30GB | Very Low | Overdamped | OOM on most hardware |

**Justification for Batch=8**:
- Fits comfortably in 16GB RAM + 4-bit quantization
- Sweet spot for stability with small datasets
- Larger batch (16) too aggressive for 82 examples (only ~10 batches total)
- Smaller batch (4) introduces gradient noise, hurts reproducibility

**Hardware Note**: 
- **With GPU**: Can use batch 16-32
- **With CPU/16GB RAM**: Batch 8 is safest option

#### Learning Rate: **5e-4** (0.0005)

**Standard Range**: 1e-4 to 3e-3 for LoRA

| LR | Convergence | Stability | Final Loss | Quality |
|----|---|---|---|---|
| 1e-4 | Slow | Extremely stable | Higher (underfit) | Lower |
| **5e-4** | **Good** | **Stable** | **Low** | **Good** |
| 1e-3 | Fast | Unstable for small data | Variable | Risk of overfitting |
| 3e-3 | Very Fast | Volatile | Often diverges | Poor |

**Justification for LR=5e-4**:
- LoRA adapters converge slower than full fine-tuning; smaller LR appropriate
- 5e-4 is empirically optimal for LoRA in literature (PEFT papers)
- 10× smaller than base model training LR (which is ~5e-3)
- Prevents catastrophic forgetting of base model knowledge
- Works well with warm-up schedule (see below)

#### Warmup Ratio: **0.1** (10% of steps)

**Rationale**:
- Total steps = 82 examples × 3 epochs / 8 batch size = ~31 total steps
- 10% warmup = ~3 steps at gradient ramp-up
- Prevents initial shock to adapter weights
- Warmup schedule: linear increase from 0 to LR over 10% of total steps

#### Logging & Saving Steps: **5 and 10**

- **Logging every 5 steps**: Monitor loss curve in real-time during 31-step training
- **Saving every 10 steps**: Save 3-4 checkpoints, enabling rollback if needed

---

### 2.5 Optimization Settings

**Optimizer**: AdamW (default, highly recommended)

**Gradient Clipping**: 1.0 (standard, prevents gradient explosion)

**Weight Decay**: 0.01 (L2 regularization, helps prevent overfitting on small dataset)

**Max Grad Norm**: 1.0 (stabilizes training)

---

## Part 3: Step-by-Step Training Procedure

### Step 1: Prepare Files

```bash
# Ensure files exist
data/curated_train.jsonl          # 82 training examples
schema/invoice_schema.md          # Schema reference
schema/po_schema.md               # Schema reference
```

### Step 2: Start LlamaFactory

```bash
llamafactory-cli webui

# Browser automatically opens, or navigate to:
# http://localhost:7860
```

### Step 3: Upload Model

1. Click **Model** tab on left sidebar
2. Select or enter model name: `meta-llama/Llama-3.2-3B-Instruct`
   - If not cached, will auto-download from Hugging Face (5-10 min)
3. Set **Quantization Method**: `4bit`
4. Click **Load Model** button
5. Wait for "Model loaded successfully"

### Step 4: Create Dataset

1. Click **Data** tab
2. Dataset Name: `invoice_extraction_dataset`
3. Data Path: `/absolute/path/to/curated_train.jsonl`
4. Dataset Format: `alpaca_en` or custom `json`
5. **Save Dataset**

### Step 5: Configure LoRA Fine-Tuning

1. Click **Fine-Tune** tab
2. **Model Parameters** section:
   - LoRA Rank: `16`
   - LoRA Alpha: `32`
   - LoRA Target Modules: `["c_attn"]`
   - LoRA Dropout: `0.05`
3. **Training Parameters** section:
   - Output Directory: `./lora_output` (or absolute path)
   - Epochs: `3`
   - Per-Device Batch Size: `8`
   - Learning Rate: `5e-4`
   - Warmup Ratio: `0.1`
   - Logging Steps: `5`
   - Save Steps: `10`
4. **Dataset Configuration**:
   - Dataset: `invoice_extraction_dataset`
   - Cutoff Length: `2048` (max tokens per example)
   - Packing: Disabled (small dataset, minimize truncation)

### Step 6: Start Training

1. Click **START TRAINING** button
2. **Monitor the Loss Curve**:
   - Opens new window showing live loss vs. step graph
   - Training should take 5-15 minutes depending on hardware
   - Loss should decrease smoothly from step 1 to ~step 20
   - By step 31 (end), loss should be ~0.1-0.3 (much lower than baseline ~2.0)

### Step 7: Save Trained Model

After training completes:
1. Click **Save** in the interface
2. LoRA adapters saved to: `./lora_output/checkpoint-XX/`
3. Merge adapters with base model (optional, for inference)

---

## Part 4: Training Configuration Screenshots

### Expected Screenshot 1: Model Loading Screen

```
┌─ Model Configuration ────────────────────────┐
│ Model: meta-llama/Llama-3.2-3B-Instruct     │
│ Quantization: 4bit (bitsandbytes)           │
│ Compute Dtype: bfloat16                     │
│ Device Map: auto                            │
│                                             │
│ [LOAD MODEL]                                │
│ Status: Downloading model... (45%)          │
│ ETA: ~3 minutes                             │
└─────────────────────────────────────────────┘
```

### Expected Screenshot 2: Fine-Tuning Configuration

```
┌─ LoRA Fine-Tuning Configuration ────────────┐
│ • LoRA Rank         : 16                    │
│ • LoRA Alpha        : 32                    │
│ • Target Modules    : ["c_attn","c_proj"]  │
│ • LoRA Dropout      : 0.05                  │
│                                             │
│ • Epochs            : 3                     │
│ • Batch Size        : 8                     │
│ • Learning Rate     : 5e-4                  │
│ • Warmup Ratio      : 0.1                   │
│ • Max Length        : 2048                  │
│ • Logging Steps     : 5                     │
│ • Save Steps        : 10                    │
│                                             │
│ [START TRAINING] [CANCEL]                  │
└─────────────────────────────────────────────┘
```

### Expected Screenshot 3: Training Loss Curve (Live)

```
LOSS CURVE - Live Monitor
┌────────────────────────────────────────────┐
│  Loss                                      │
│  2.5 |     Training Loss vs Steps          │
│      |  \                                   │
│  2.0 |   \                                  │
│      |    \___                              │
│  1.5 |        \___                          │
│      |            \___                      │
│  1.0 |                \___                  │
│      |                    \__               │
│  0.5 |                       \__             │
│      |                          \___        │
│  0.0 |________________________________\___  │
│      └────────────────────────────────────┘
│        0         10        20        30    │
│                    Step                    │
│                                            │
│ Current Step: 28/31                        │
│ Epoch: 2/3 · Elapsed: 8 min 42s           │
│ ETA: ~3 minutes remaining                 │
└────────────────────────────────────────────┘
```

### Expected Screenshot 4: After Training Completion

```
┌─ Training Complete ─────────────────────────┐
│ ✓ Training finished successfully            │
│                                             │
│ Final Statistics:                           │
│ • Total Steps: 31                          │
│ • Final Loss: 0.187                        │
│ • Training Time: 11 minutes 24 seconds     │
│ • Epochs Completed: 3/3                    │
│                                             │
│ Checkpoints Saved:                         │
│ 1. lora_output/checkpoint-10               │
│ 2. lora_output/checkpoint-20               │
│ 3. lora_output/checkpoint-31 (BEST)       │
│                                             │
│ Next Steps:                                 │
│ [SAVE MODEL] [EVALUATE] [MERGE & EXPORT]  │
└─────────────────────────────────────────────┘
```

---

## Part 5: Expected Training Dynamics

### Loss Curve Behavior

**Healthy Training Pattern**:
```
Epoch 1:  Loss drops from ~2.5 to ~1.2  (50% reduction)
Epoch 2:  Loss drops from ~1.2 to ~0.4  (65% reduction)
Epoch 3:  Loss plateaus at ~0.1-0.3     (diminishing returns)
```

**Red Flags**:
- **Loss doesn't drop** → Learning rate too low, or data format issue
- **Loss goes to zero by step 5** → Overfitting, reduce epochs to 2
- **Loss oscillates wildly** → Learning rate too high, reduce to 2e-4
- **Loss increases mid-training** → Gradient explosion, reduce batch size to 4

---

## Part 6: Hardware-Specific Configurations

### For CPU-Only Training (Slow but works)

```
- Device: CPU
- No Quantization (or 8-bit if supported)
- Batch Size: 4
- Accumulation: 2
- Learning Rate: 2e-4
- Expected Time: 1-2 hours
```

### For Single GPU (V100, A100, RTX 4090)

```
- Batch Size: 16
- Gradient Accumulation: 1
- Learning Rate: 5e-4
- Expected Time: 5-10 minutes
```

### For Multi-GPU Setup

```
- Batch Size: 8 per device
- Gradient Accumulation: 2 (for effective batch of 32)
- Learning Rate: 1e-3
- Distributed Training: Enabled
- Expected Time: 2-5 minutes
```

---

## Part 7: Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| CUDA out of memory | Batch size too large | Reduce batch to 4, enable gradient checkpointing |
| Model won't load | Quantization incompatible | Use 8-bit instead of 4-bit |
| Training extremely slow | CPU-only mode with no optimization | Install CUDA, enable GPU |
| Loss stuck at 2.5 | Learning rate too low | Increase to 1e-3 |
| Loss is NaN | Learning rate explosion | Reduce to 1e-4, enable gradient clipping |
| Out of disk space | Model checkpoints too large | Delete old checkpoints from lora_output/ |

---

## Conclusion

This configuration is optimized for training Llama-3.2-3B-Instruct on a small, domain-specific dataset (82 structured invoice/PO examples) using LoRA. The chosen parameters balance:

- **Accuracy**: Rank 16, Alpha 32 provides sufficient expressiveness
- **Overfitting Prevention**: 3 epochs, small learning rate, dropout
- **Practical Feasibility**: Runs on 16GB RAM laptop with 4-bit quantization
- **Training Speed**: Completes in ~10-15 minutes on consumer hardware

Expected outcome: Parse success rate improvement from 70% baseline to 92-98% post-training.
