# Related Repositories to Fork for Comprehensive DeepSeek R1 Understanding

## Core Repositories

### 1. deepseek-ai/DeepSeek-V3 ⭐ CRITICAL
**URL**: https://github.com/deepseek-ai/DeepSeek-V3
**Purpose**: Base model architecture for R1-Zero and R1
**Key Files to Annotate**:
- Architecture specification (MoE, MHLA)
- Model implementation
- Training infrastructure
- Inference optimization
- Tokenizer configuration
- Long context (128K) support

**Why Critical**: R1 is built on DeepSeek-V3-Base, understanding the architecture is fundamental

---

### 2. vllm-project/vllm ⭐ IMPORTANT
**URL**: https://github.com/vllm-project/vllm
**Purpose**: Recommended inference framework for R1-Distill models
**Key Files to Annotate**:
- PagedAttention implementation
- Continuous batching
- Tensor parallelism (for multi-GPU)
- Sampling methods (temperature, top-p, top-k)
- Model loading and configuration

**Why Important**: Official recommendation for running R1-Distill locally

---

### 3. sgl-project/sglang
**URL**: https://github.com/sgl-project/sglang
**Purpose**: Alternative inference framework mentioned in README
**Key Files to Annotate**:
- SGLang runtime
- Model serving
- Comparison with vLLM

**Why Useful**: Alternative deployment option for R1 models

---

## Distillation Base Model Repositories

### 4. QwenLM/Qwen2.5 ⭐ IMPORTANT
**URL**: https://github.com/QwenLM/Qwen2.5
**Purpose**: Base models for 4 of 6 R1-Distill models
**Key Files to Annotate**:
- Qwen2.5-Math-1.5B integration
- Qwen2.5-Math-7B integration
- Qwen2.5-14B integration
- Qwen2.5-32B integration
- Tokenizer adaptation
- Fine-tuning configuration

**Why Important**: Half of R1-Distill models use Qwen base

---

### 5. meta-llama/llama
**URL**: https://github.com/meta-llama/llama (or HuggingFace model repos)
**Purpose**: Base models for 2 of 6 R1-Distill models
**Key Files to Annotate**:
- Llama-3.1-8B integration
- Llama-3.3-70B-Instruct integration
- Tokenizer differences vs Qwen
- Fine-tuning configuration

**Why Useful**: Alternative distillation base, important for comparison

---

## Reinforcement Learning Frameworks

### 6. OpenRLHF or Custom RL Implementation
**Note**: DeepSeek likely uses internal RL infrastructure, but we can reference:
- **OpenRLHF**: https://github.com/OpenRLHF/OpenRLHF
- **TRL (Transformer Reinforcement Learning)**: https://github.com/huggingface/trl

**Purpose**: Understand GRPO implementation
**Key Concepts to Document**:
- GRPO algorithm implementation
- Reward model computation
- Policy optimization
- Group-based advantage estimation

**Why Useful**: Educational reference for understanding R1's RL training

---

## Benchmark Repositories

### 7. AIME/MATH Benchmark Data
**Sources**:
- MATH dataset: https://github.com/hendrycks/math
- AIME problems: Various sources

**Purpose**: Understanding evaluation protocols
**Key Files**:
- Problem formats
- Answer verification logic
- Evaluation scripts

---

### 8. Codeforces/LiveCodeBench
**Sources**:
- LiveCodeBench: https://livecodebench.github.io/
- Codeforces: Public API

**Purpose**: Code generation evaluation
**Key Files**:
- Test case generation
- Code execution and verification
- Rating calculation

---

### 9. MMLU Benchmark
**URL**: https://github.com/hendrycks/test
**Purpose**: Knowledge benchmark evaluation
**Key Files**:
- Subject categories
- Evaluation scripts
- Pass@1 calculation

---

## Supporting Tools and Frameworks

### 10. HuggingFace Transformers
**URL**: https://github.com/huggingface/transformers
**Purpose**: Model loading and fine-tuning
**Note**: README states "Hugging Face's Transformers has not been directly supported yet" for full R1, but Distill models work

---

### 11. DeepSpeed
**URL**: https://github.com/microsoft/DeepSpeed
**Purpose**: Potential training optimization framework
**Note**: DeepSeek may use this for efficient training

---

## Summary Table

| Repository | Priority | Purpose | Files to Annotate |
|------------|----------|---------|-------------------|
| DeepSeek-V3 | ⭐⭐⭐ Critical | Base architecture | 8 files |
| vLLM | ⭐⭐⭐ Critical | Inference | 4 files |
| Qwen2.5 | ⭐⭐ Important | Distillation base | 4 files |
| Llama | ⭐⭐ Important | Distillation base | 2 files |
| SGLang | ⭐ Useful | Alternative inference | 2 files |
| OpenRLHF/TRL | ⭐ Useful | RL reference | 4 files |
| MATH/AIME | ⭐ Useful | Benchmarks | 2 files |
| LiveCodeBench | ⭐ Useful | Code benchmarks | 2 files |
| MMLU | ⭐ Useful | Knowledge benchmarks | 2 files |

**Total External Files**: ~30 files (combined with 30 current repo files = 60 total)

---

## Forking Strategy

### Phase 1: Critical Dependencies (Week 1-2)
1. Fork `deepseek-ai/DeepSeek-V3`
2. Fork `vllm-project/vllm`
3. Create annotation branches

### Phase 2: Distillation Bases (Week 3-4)
1. Fork `QwenLM/Qwen2.5`
2. Reference `meta-llama/llama` (may not need full fork)
3. Annotate integration points

### Phase 3: Supporting Repos (Week 5-6)
1. Reference RL frameworks (OpenRLHF/TRL)
2. Reference benchmark repos
3. Document interfaces

---

## Alternative Approach: Focused Annotation

Since some repos are very large (e.g., vLLM, Transformers), we can:

**Option A**: Fork entire repos and annotate specific files
**Option B**: Create standalone annotation documents that reference external code
**Option C**: Hybrid approach - fork critical repos, reference others

**Recommendation**: Option C (Hybrid)
- **Fork**: DeepSeek-V3, vLLM (critical paths only)
- **Reference**: Qwen, Llama, benchmarks (link to specific files)
- **Document**: RL frameworks (explain concepts with pseudocode)

---

## Repository Organization

```
DeepSeek-R1-Comprehensive/
├── forked-repos/
│   ├── DeepSeek-V3/
│   │   ├── annotated/
│   │   └── original/
│   └── vllm/
│       ├── annotated/
│       └── original/
├── external-references/
│   ├── qwen2.5/
│   ├── llama/
│   ├── rl-frameworks/
│   └── benchmarks/
└── annotations/
    ├── deepseek-v3/
    ├── vllm/
    └── external-integrations/
```

---

## Action Items

- [ ] Fork DeepSeek-V3 repository
- [ ] Fork vLLM repository (or specific components)
- [ ] Create annotation branches for each fork
- [ ] Set up reference documentation structure for external repos
- [ ] Begin annotating DeepSeek-V3 architecture
- [ ] Begin annotating vLLM inference code
- [ ] Document integration points with Qwen/Llama
- [ ] Create RL framework reference documentation
- [ ] Set up benchmark evaluation documentation
