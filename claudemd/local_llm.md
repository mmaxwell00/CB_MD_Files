# Local LLM Setup for Development on Mac Mini M4 Pro

**Date:** 2026-03-09
**Hardware:** Mac Mini M4 Pro, 24GB RAM, 2TB SSD
**Goal:** Run local LLM for application development, agent creation, and MCP server development

---

## High-Level Outline

### 1. Hardware Assessment
- Your Mac Mini M4 Pro specs and suitability
- Memory constraints and model size implications
- Performance expectations

### 2. Model Selection
- Model families suitable for 24GB RAM
- Trade-offs: size vs. capability
- Recommended models for coding tasks

### 3. Inference Engine/Runtime
- Local LLM runners (Ollama, LM Studio, etc.)
- Performance optimization for Apple Silicon
- GPU acceleration via Metal

### 4. Development Environment Integration
- IDE extensions and plugins
- Code completion vs. full agent capabilities
- Terminal/CLI tools

### 5. Specialized Use Cases
- Coding assistants (general development)
- Agent frameworks (building autonomous agents)
- MCP server development (Model Context Protocol)

### 6. Practical Considerations
- Storage requirements (models + datasets)
- Response speed expectations
- When to use local vs. cloud models
- Cost analysis

### 7. Getting Started Path
- Recommended installation order
- Test workflow
- Iterative improvement approach

---

## Detailed Expansion: Sections 1-3

## 1. Hardware Assessment

### Your Mac Mini M4 Pro Specifications
- **CPU**: M4 Pro chip with excellent single-core and multi-core performance
- **Unified Memory**: 24GB shared between CPU and GPU
- **Storage**: 2TB SSD (plenty for multiple models)
- **GPU**: Integrated GPU with Metal acceleration (Apple Silicon's secret weapon)

### Suitability for Local LLMs
**Strengths:**
- Apple Silicon's unified memory architecture is excellent for LLMs (no CPU↔GPU transfer bottleneck)
- Metal Performance Shaders provide hardware acceleration
- Energy efficient compared to discrete GPU setups
- M4 Pro's enhanced Neural Engine

**Limitations:**
- 24GB RAM constrains you to models roughly **≤20B parameters** at reasonable speeds
- Larger models (70B+) would require quantization and will be very slow
- Cannot run full-precision large models that cloud services use

### Memory Math for Model Sizing
Quick formula: **RAM needed ≈ model parameters × bytes per parameter**

- **4-bit quantization**: ~0.5-0.6 GB per billion parameters
- **8-bit quantization**: ~1 GB per billion parameters
- **16-bit (FP16)**: ~2 GB per billion parameters

**Examples:**
- 7B model (4-bit): ~4GB → leaves 20GB for OS and context
- 13B model (4-bit): ~7GB → leaves 17GB
- 34B model (4-bit): ~18GB → leaves 6GB (tight but workable)
- 70B model (4-bit): ~40GB → **won't fit comfortably**

---

## 2. Model Selection

### Best Models for Coding on 24GB RAM

#### Tier 1: Optimal for Your Setup (Highly Recommended)

**Qwen 2.5 Coder 32B** (4-bit quantized)
- Size: ~18-20GB
- Strengths: Specifically trained for coding, excellent at multiple languages
- Context: 32K tokens
- Best for: General coding, refactoring, debugging

**DeepSeek Coder V2 16B** (4-bit quantized)
- Size: ~9GB
- Strengths: Strong coding performance, fast inference
- Context: 16K tokens
- Best for: Quick responses, real-time coding assistance

**CodeLlama 34B** (4-bit quantized)
- Size: ~19GB
- Strengths: Meta's coding specialist, good instruction following
- Context: 16K tokens
- Best for: Code generation, explanation

#### Tier 2: Lighter but Still Capable

**Qwen 2.5 Coder 14B** (8-bit or 4-bit)
- Size: ~8GB (4-bit)
- Strengths: Excellent coding for its size, very fast
- Best for: When you need speed over maximum capability

**Llama 3.1 8B Instruct** (8-bit)
- Size: ~8GB
- Strengths: General-purpose, good reasoning, decent coding
- Best for: Mixed tasks (not just coding)

#### Tier 3: Experimental/Specialized

**Mistral 7B variants** (various quantizations)
- Size: ~4-8GB depending on quantization
- Strengths: Fast, efficient, good at following instructions
- Best for: Lightweight tasks, testing

### Models Specifically for Agent Building

**Hermes 2 Pro** (based on Mistral or Llama, 7B-13B)
- Trained for function calling and agent behaviors
- Good at structured outputs (JSON, tool use)

**OpenHermes 2.5** (similar)
- Strong at multi-turn conversations
- Good instruction following

### Trade-offs to Consider

| Factor | Smaller Models (7-14B) | Larger Models (30-34B) |
|--------|------------------------|------------------------|
| **Speed** | Fast (1-50 tokens/sec) | Slower (5-20 tokens/sec) |
| **Quality** | Good for straightforward tasks | Better reasoning, edge cases |
| **Context** | More RAM for context window | Less RAM available |
| **Learning Curve** | May need more prompt engineering | More forgiving prompts |

---

## 3. Inference Engine/Runtime

### Primary Options Ranked

#### Option 1: Ollama ⭐ Recommended for Starting

**Pros:**
- Dead simple installation: `brew install ollama`
- Automatic model management
- Optimized for Apple Silicon out of the box
- Great CLI interface
- Built-in API server (OpenAI-compatible)
- Large model library

**Cons:**
- Less fine-grained control over parameters
- Fewer UI options (CLI-first)

**Installation:**
```bash
brew install ollama
ollama pull qwen2.5-coder:32b-instruct-q4_K_M
ollama run qwen2.5-coder:32b-instruct-q4_K_M
```

**Best for:** Developers comfortable with CLI, API integration, running models as services

---

#### Option 2: LM Studio ⭐ Best GUI Experience

**Pros:**
- Beautiful native Mac app
- Easy model discovery and download
- Visual parameter tuning
- Built-in chat interface
- Local API server
- Hardware monitoring

**Cons:**
- Larger application footprint
- Updates can be slower

**Installation:**
- Download from [lmstudio.ai](https://lmstudio.ai)
- Drag to Applications
- Browse and download models through UI

**Best for:** Users who prefer GUI, want to experiment with settings, visual feedback

---

#### Option 3: llama.cpp ⚙️ For Advanced Users

**Pros:**
- Maximum control and performance tuning
- Direct Metal acceleration
- Smallest footprint
- Can compile custom optimizations

**Cons:**
- Manual model conversion sometimes needed
- Less user-friendly
- More command-line expertise required

**Installation:**
```bash
brew install llama.cpp
```

**Best for:** Advanced users wanting maximum performance, custom workflows

---

#### Option 4: MLX + MLX-LM 🔬 Apple's Framework

**Pros:**
- Apple's official ML framework for Apple Silicon
- Potentially best Metal optimization
- Good for experimentation and research

**Cons:**
- More technical setup (Python environment)
- Smaller model ecosystem
- Less turnkey than Ollama/LM Studio

**Installation:**
```bash
pip install mlx mlx-lm
```

**Best for:** Python developers, those wanting to fine-tune models, research

---

### Performance Optimization Features to Look For

✅ **Metal GPU Acceleration** - All options support this
✅ **Quantization Support** - 4-bit (Q4_K_M) is sweet spot for 24GB
✅ **Context Window Management** - Important for long coding sessions
✅ **Batch Processing** - Better throughput for multiple requests
✅ **Memory Mapping** - Reduces RAM pressure

### Recommended Configuration

**For Ollama (recommended):**
```bash
# In ~/.ollama/config (or set via API)
OLLAMA_MAX_LOADED_MODELS=2  # Keep 2 models in RAM
OLLAMA_NUM_PARALLEL=2        # Handle 2 requests simultaneously
OLLAMA_GPU_LAYERS=-1         # Use all available GPU layers
```

---

## Summary & Recommendation

**For your Mac Mini M4 Pro setup:**

1. **Start with Ollama** - easiest path to get running
2. **Install Qwen 2.5 Coder 32B (4-bit)** - best coding model that fits your RAM
3. **Also grab DeepSeek Coder V2 16B** - faster alternative for quick queries
4. **Consider LM Studio** as a secondary tool for GUI experimentation

**Realistic expectations:**
- Response time: 10-30 tokens/second (comfortable for reading)
- Quality: Very good for coding tasks, comparable to GPT-3.5, below GPT-4/Claude
- Cost: $0 after initial setup
- Privacy: Fully local

---

## Questions for Discussion

Before proceeding to sections 4-7:

1. Do you prefer CLI or GUI tools?
2. Are you planning to integrate this with existing IDEs (VS Code, Cursor, etc.)?
3. What's your primary use case split: general coding? agent development? MCP servers?
4. Have you used any local LLMs before?

---

## Next Sections to Cover

- Section 4: Development Environment Integration
- Section 5: Specialized Use Cases
- Section 6: Practical Considerations
- Section 7: Getting Started Path
