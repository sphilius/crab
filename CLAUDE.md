# CRAB: Cross-platform Agent Benchmark - Developer Documentation

## Repository Overview

**CRAB** (Cross-platform Agent Benchmark for Multimodal Embodied Language Model Agents) is a comprehensive Python framework for building and evaluating LLM agent benchmarks across multiple platforms and environments. Developed by CAMEL-AI.org, this project provides researchers and developers with a standardized way to test and measure the performance of multimodal language model agents performing real-world tasks.

**Repository**: https://github.com/camel-ai/crab
**Documentation**: https://camel-ai.github.io/crab/
**Package**: `crab-framework` on PyPI (v0.1.2)
**License**: Apache License 2.0
**Paper**: [arXiv:2407.01511](https://arxiv.org/abs/2407.01511)

---

## Project Purpose

CRAB addresses a critical need in AI research: **standardized, cross-platform benchmarking for embodied language model agents**. The framework enables:

1. **Cross-platform Evaluation**: Test agents across different operating systems (Ubuntu, Android) and execution contexts
2. **Multimodal Testing**: Evaluate agents that can process both visual and textual information
3. **Fine-grained Metrics**: Novel graph-based evaluation providing detailed performance insights
4. **Python-Native Development**: Define environments, actions, and tasks using intuitive Python decorators
5. **Flexible Deployment**: Support for local, Docker, VM, or distributed physical machine deployments

---

## Architecture & Components

### Core Framework (`/crab`)

**~4,082 lines of Python code** organized into:

#### 1. **Core Module** (`crab/core/`)
- **Environment**: Base environment abstraction supporting local and remote execution
- **Benchmark**: Controller managing multiple environments and task evaluation
- **GraphEvaluator**: Novel DAG-based evaluation system for fine-grained metrics
- **Decorators**: `@action` and `@evaluator` decorators for defining components
- **AgentPolicy**: Base class for agent behavior policies
- **BackendModel**: Abstraction for LLM backends
- **TaskGenerator**: System for generating benchmark tasks
- **Experiment**: Framework for running full experiments

#### 2. **Actions** (`crab/actions/`)
Pre-built action libraries for:
- **Android**: Mobile device interactions via ADB
- **Desktop**: GUI automation (PyAutoGUI, screenshot capture, mouse/keyboard)
- **File**: File system operations
- **System**: System-level commands
- **Visual Prompt**: GroundingDino-based visual understanding

#### 3. **Agents** (`crab/agents/`)

**Backend Models**:
- `OpenAIModel`: GPT-4o, GPT-4-turbo support with tool calling
- `ClaudeModel`: Anthropic Claude integration
- `GeminiModel`: Google Gemini support
- `CamelModel`: CAMEL-AI agent integration
- Support for both tool calling and JSON-structured output
- VLLM and SGLang support for open-source models (Pixtral, LLaVa-OneVision)

**Agent Policies**:
- `SingleAgentPolicy`: Single agent handling all environments
- `MultiAgentByFunc`: Multiple agents split by function type
- `MultiAgentByEnv`: Multiple agents split by environment

#### 4. **Server** (`crab/server/`)
FastAPI-based server for remote environment execution:
- RESTful API for action execution
- Encryption support for secure communication
- Middleware for logging and error handling
- Configurable via Pydantic settings

#### 5. **Utilities** (`crab/utils/`)
- Performance measurement decorators
- Encryption/decryption utilities
- Common helper functions

### Benchmark v0 (`/crab-benchmark-v0`)

The first official benchmark release includes:

**Environments**:
- **Ubuntu Desktop**: KVM-based virtual machine (requires 32GB RAM, monitor)
- **Android**: ADB-connected device/emulator (tested with Pixel 8 Pro emulator)

**Dataset** (100+ tasks):
- **36 Android tasks**: Mobile-specific operations
- **77 Ubuntu tasks**: Desktop computing tasks
- **10 Cross-platform tasks**: Multi-environment workflows
- **Handmade tasks**: Semantically complex, manually crafted scenarios
- **59 evaluator functions**: Comprehensive evaluation coverage

**Task Definition**:
- Sub-tasks defined via Pydantic models in Python
- Composed tasks stored as JSON files
- Graph-based task dependencies for complex workflows

---

## What's Been Accomplished

### ✅ Core Framework (Completed)
1. **Foundation Architecture**
   - Decorator-based action/evaluator definition system
   - Environment abstraction with local/remote execution
   - Multi-environment benchmark orchestration
   - Graph-based task evaluation (DAG structure)

2. **Backend Integrations**
   - OpenAI GPT-4o/GPT-4-turbo
   - Anthropic Claude
   - Google Gemini
   - CAMEL-AI agents
   - Open-source model support (VLLM, SGLang)

3. **Action Libraries**
   - Desktop automation (screenshot, mouse, keyboard)
   - Android automation (ADB integration)
   - File system operations
   - Visual grounding with GroundingDino transformers

4. **Infrastructure**
   - FastAPI server for remote environments
   - Encryption support for secure communication
   - CSV logging for trajectory tracking
   - Performance measurement tools

### ✅ Benchmark v0 (Released)
1. **Environments**
   - Ubuntu KVM environment with setup guides
   - Android emulator integration
   - Google Cloud Platform deployment option

2. **Dataset**
   - 100+ tasks across single and cross-platform scenarios
   - 59 evaluator functions
   - JSON-based task composition system

3. **Documentation**
   - Comprehensive docs site (Sphinx + MyST + Book theme)
   - Quickstart guides
   - Benchmark setup tutorials (local and GCP)
   - API documentation

### ✅ Development Infrastructure
1. **CI/CD**
   - GitHub Actions pytest workflow
   - Ruff linting integration
   - Pre-commit hooks
   - Automated documentation builds
   - PyPI release automation

2. **Code Quality**
   - Type hints throughout (mypy)
   - Comprehensive test suite (`/test`)
   - Code formatting (ruff)
   - License headers on all files

3. **Community**
   - GitHub issue templates (bug reports, features, questions)
   - Discord community
   - WeChat group
   - Slack channel
   - Twitter presence

---

## Recent Development History

### Recent Milestones (Last 30 commits)

1. **Community Growth** (Nov 2024)
   - Added WeChat group QR code for Chinese community
   - QR code format updates

2. **Code Quality** (Oct-Nov 2024)
   - `#40`: Agent code refactoring and cleanup
   - `#38`: Passed ruff linting checks
   - `#29`: Refactored visual prompting to use transformers GroundingDino

3. **Bug Fixes**
   - `#45`: Fixed CAMEL model compatibility with open-source models
   - Various experiment and benchmark fixes

4. **Features**
   - `#28`: CAMEL model updates and enhancements
   - `#20`: Encryption support for secure communication
   - `#10`: CAMEL agent integration as backend model
   - Added length2 tasks to benchmark

5. **Documentation** (Sept 2024)
   - `#17`: Complete documentation setup
   - Demo video added to README
   - Issue templates and GitHub workflow improvements

6. **Platform Compatibility**
   - `#8`: Windows compatibility fixes
   - Path handling improvements

---

## What's Working Well

### Strengths

1. **Framework Design**
   - ✅ Intuitive decorator-based API (`@action`, `@evaluator`)
   - ✅ Clean separation of concerns (environment, benchmark, agent, model)
   - ✅ Flexible deployment options (local, remote, cloud)
   - ✅ Type-safe Pydantic models throughout

2. **Extensibility**
   - ✅ Easy to add new actions (just decorate a Python function)
   - ✅ Pluggable backend model system
   - ✅ Custom environment support
   - ✅ Flexible agent policies

3. **Evaluation**
   - ✅ Novel graph-based evaluation (DAG structure)
   - ✅ Fine-grained metrics (completeness, step efficiency)
   - ✅ Multiple evaluation modes (single/multi-environment)
   - ✅ Trajectory logging for analysis

4. **Developer Experience**
   - ✅ Comprehensive documentation
   - ✅ Working examples (`examples/single_env.py`, `examples/multi_env.py`)
   - ✅ Good test coverage
   - ✅ Active maintenance

5. **Research Value**
   - ✅ Published paper with citations
   - ✅ Reproducible benchmark
   - ✅ Cross-platform evaluation capability
   - ✅ Multimodal agent support

---

## Current Limitations & Known Issues

### Areas for Improvement

1. **Setup Complexity**
   - ⚠️ Ubuntu environment requires significant Linux expertise (KVM setup)
   - ⚠️ Hardware requirements are steep (32GB RAM, dedicated monitor)
   - ⚠️ GCP setup requires cloud billing (~$0.40/hour)

2. **Platform Coverage**
   - ⚠️ Limited to Ubuntu and Android
   - ⚠️ No macOS or Windows environment support
   - ⚠️ No web browser automation environment

3. **Model Support**
   - ⚠️ JSON output only works with OpenAI and SGLang
   - ⚠️ Some models don't support all features (base_url, api_key)
   - ⚠️ Open-source model setup requires separate VLLM/SGLang hosting

4. **Documentation Gaps**
   - ⚠️ Missing advanced usage examples
   - ⚠️ Limited guidance on creating custom environments
   - ⚠️ No performance tuning guide

5. **Testing**
   - ⚠️ Some tests require specific environment setup
   - ⚠️ No integration tests for full benchmark runs
   - ⚠️ Limited coverage of edge cases

---

## What's Next: Development Roadmap

### High Priority

1. **Expand Platform Support**
   - [ ] macOS environment support
   - [ ] Windows native environment (not just WSL)
   - [ ] Web browser automation environment
   - [ ] Mobile iOS support

2. **Improve Usability**
   - [ ] Simplified setup process (Docker Compose for Ubuntu env)
   - [ ] Reduce hardware requirements (lighter-weight VMs)
   - [ ] Better error messages and debugging tools
   - [ ] Setup wizard/installer script

3. **Enhance Dataset**
   - [ ] Add more cross-platform tasks (currently only 10)
   - [ ] Create domain-specific task suites (coding, research, creative)
   - [ ] Add multilingual tasks
   - [ ] Increase task complexity levels

4. **Agent Improvements**
   - [ ] Add more agent policies (hierarchical, planning-based)
   - [ ] Support for agent memory/learning
   - [ ] Multi-agent collaboration scenarios
   - [ ] Tool use evaluation

### Medium Priority

5. **Performance & Scalability**
   - [ ] Parallel task execution
   - [ ] Distributed benchmark running
   - [ ] Result caching and checkpointing
   - [ ] Performance profiling tools

6. **Model Support**
   - [ ] More open-source model integrations
   - [ ] Fine-tuning support for custom models
   - [ ] Multi-modal model evaluation (audio, video)
   - [ ] Unified configuration for all model types

7. **Evaluation Enhancements**
   - [ ] More sophisticated graph metrics
   - [ ] Human evaluation integration
   - [ ] Cost tracking (API calls, tokens)
   - [ ] Safety and alignment metrics

8. **Developer Tools**
   - [ ] Interactive debugger for agent runs
   - [ ] Visualization tools for trajectories
   - [ ] Benchmark result comparison tools
   - [ ] Task creation wizard

### Long-term Vision

9. **Research Features**
   - [ ] Benchmark versioning and leaderboards
   - [ ] Standardized evaluation protocols
   - [ ] Dataset augmentation tools
   - [ ] Adversarial testing capabilities

10. **Community Growth**
    - [ ] Contribution guidelines for new tasks
    - [ ] Community-submitted environment templates
    - [ ] Regular benchmark challenges/competitions
    - [ ] Educational materials and tutorials

---

## Project Statistics

- **Lines of Code**: ~4,082 (core framework)
- **Test Files**: 13 test modules
- **Dependencies**: 40+ packages (core + optional)
- **Supported Models**: 5+ backend types
- **Benchmark Tasks**: 100+ tasks
- **Evaluator Functions**: 59
- **GitHub Stars**: Growing (check repo)
- **Recent Activity**: Active development (commits in last month)

---

## Quick Start for Developers

### Installation

```bash
# Basic installation
pip install crab-framework[client]

# Development installation
git clone https://github.com/camel-ai/crab.git
cd crab
poetry install
```

### Running Examples

```bash
# Set your API key
export OPENAI_API_KEY=<your-key>

# Run single environment example
python examples/single_env.py

# Run multi-environment example
python examples/multi_env.py
```

### Creating a Custom Action

```python
from crab import action

@action
def my_custom_action(parameter: str, env) -> str:
    """Description of what this action does.

    Args:
        parameter: Description of the parameter
        env: Environment instance (auto-injected)

    Returns:
        Result of the action
    """
    # Your implementation here
    return f"Action executed with {parameter}"
```

### Creating a Custom Evaluator

```python
from crab import evaluator

@evaluator(env_name="my_env")
def check_something(env) -> bool:
    """Check if a condition is met.

    Args:
        env: Environment instance

    Returns:
        True if condition is met, False otherwise
    """
    # Your evaluation logic here
    return True
```

---

## Contributing

The project welcomes contributions! Areas where help is needed:

1. **New Environment Templates**: More platforms and use cases
2. **Task Creation**: Expand the benchmark dataset
3. **Backend Models**: Integrate new LLM providers
4. **Documentation**: Tutorials, guides, examples
5. **Bug Fixes**: See GitHub issues
6. **Performance**: Optimization and profiling

### Development Workflow

1. Fork the repository
2. Create a feature branch
3. Make changes with tests
4. Run `poetry run pytest test/`
5. Run `poetry run ruff check .`
6. Submit a pull request

---

## Resources

- **Documentation**: https://camel-ai.github.io/crab/
- **Website & Demos**: https://crab.camel-ai.org/
- **Blog Post**: https://www.camel-ai.org/post/crab
- **Chinese Blog**: https://dandansamax.github.io/posts/crab-paper/
- **Paper**: https://arxiv.org/abs/2407.01511
- **Discord**: https://discord.camel-ai.org/
- **CAMEL-AI**: https://www.camel-ai.org/

---

## Citation

```bibtex
@misc{xu2024crab,
  title={CRAB: Cross-environment Agent Benchmark for Multimodal Language Model Agents},
  author={Tianqi Xu and Linyao Chen and Dai-Jie Wu and Yanjun Chen and Zecheng Zhang and Xiang Yao and Zhiqiang Xie and Yongchao Chen and Shilong Liu and Bochen Qian and Philip Torr and Bernard Ghanem and Guohao Li},
  year={2024},
  eprint={2407.01511},
  archivePrefix={arXiv},
  primaryClass={cs.AI},
  url={https://arxiv.org/abs/2407.01511},
}
```

---

## Maintainers

- **Lead**: Tianqi Xu (tianqi.xu@kaust.edu.sa)
- **Organization**: CAMEL-AI.org

---

*Last Updated: November 2025*
*CRAB Framework Version: 0.1.2*
*This document provides a comprehensive overview for developers, researchers, and contributors working with the CRAB framework.*
