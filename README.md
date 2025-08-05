# Deep Learning Refresher: From Fundamentals to Advanced NLP

A comprehensive collection of Jupyter notebooks designed to refresh and reinforce essential deep learning concepts, with special emphasis on Natural Language Processing (NLP). Each notebook provides hands-on implementation with detailed explanations perfect for both learning and review.

## 🎯 Project Overview

This repository serves as a complete refresher course covering the evolution of deep learning from basic neural networks to cutting-edge language models and AI agents. Each notebook is self-contained with clear explanations, practical examples, and real-world applications.

## 📚 Table of Contents

### 🏗️ Fundamentals
- **[Feed-Forward Networks](./feed_forward/)** - Basic neural networks for digit recognition
- **[Convolutional Neural Networks (CNN)](./cnn/)** - Image processing and computer vision
- **[Recurrent Neural Networks (RNN/LSTM/GRU)](./rnn/)** - Sequential data and time series

### 🔤 Natural Language Processing Core
- **[Word Embeddings](./embeddings/)** - Word2Vec, GloVe, and FastText implementations
- **[Attention Mechanisms](./attention/)** - Self-attention and cross-attention from scratch
- **[Transformers](./transformers/)** - Complete transformer architecture implementation
- **[BERT and Variants](./bert/)** - Bidirectional encoder representations

### 🚀 Advanced NLP
- **[Transfer Learning](./transfer_learning/)** - Fine-tuning pre-trained models
- **[Prompt Engineering](./prompt_engineering/)** - Effective prompting strategies
- **[Parameter-Efficient Fine-tuning](./peft/)** - LoRA, Adapters, and Prompt Tuning
- **[Large Language Models](./llm/)** - GPT architecture and scaling laws

### 🌐 Multimodal & Advanced Applications
- **[Vision-Language Models](./multimodal/)** - CLIP, DALL-E, and multimodal fusion
- **[Retrieval-Augmented Generation (RAG)](./rag/)** - Knowledge-enhanced text generation
- **[AI Agents](./agents/)** - ReAct, tool usage, and autonomous systems
- **[Reinforcement Learning from Human Feedback](./rlhf/)** - Aligning models with preferences

## 🛠️ Setup and Installation

### Prerequisites

```bash
# Create virtual environment
python -m venv deep_learning_env
source deep_learning_env/bin/activate  # Linux/Mac
# or
deep_learning_env\Scripts\activate     # Windows

# Install core dependencies
pip install -r requirements.txt
```

### Requirements

```txt
torch>=2.0.0
transformers>=4.21.0
datasets>=2.0.0
numpy>=1.21.0
matplotlib>=3.5.0
seaborn>=0.11.0
jupyter>=1.0.0
ipywidgets>=7.6.0
tqdm>=4.64.0
scikit-learn>=1.1.0
pandas>=1.4.0
nltk>=3.7
spacy>=3.4.0
huggingface-hub>=0.10.0
wandb>=0.13.0
```

### Quick Start

```bash
# Clone the repository
git clone https://github.com/nguyenhongquy/deep-learning-refresher.git
cd deep-learning-refresher

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Lab
jupyter lab
```

## 📖 Learning Path

### 🎓 Beginner Track (Start Here)
1. **Feed-Forward Networks** → Basic neural network concepts
2. **CNN** → Image processing fundamentals  
3. **RNN/LSTM** → Sequential data handling
4. **Word Embeddings** → Text representation basics

### 🚀 Intermediate Track
5. **Attention Mechanisms** → Understanding attention
6. **Transformers** → Modern NLP architecture
7. **BERT** → Bidirectional language understanding
8. **Transfer Learning** → Leveraging pre-trained models

### 🔬 Advanced Track
9. **Prompt Engineering** → Effective model interaction
10. **Large Language Models** → Scaling and emergent abilities
11. **Multimodal Models** → Vision-language integration
12. **AI Agents** → Autonomous reasoning systems

## 🎯 Key Features

### 📝 Comprehensive Documentation
- **Detailed comments** explaining every concept
- **Mathematical intuitions** behind algorithms
- **Code walkthroughs** with visual explanations
- **Best practices** and common pitfalls

### 🔬 Hands-On Implementation
- **From-scratch implementations** for deep understanding
- **Industry-standard libraries** (PyTorch, Transformers)
- **Real datasets** and practical examples
- **Performance benchmarks** and optimization tips

### 📊 Visual Learning
- **Architecture diagrams** for each model type
- **Training curves** and performance metrics
- **Attention visualizations** and interpretability
- **Interactive widgets** for parameter exploration

## 🗂️ Repository Structure

```
deep-learning-refresher/
├── README.md
├── requirements.txt
├── setup.py
│
├── fundamentals/
│   ├── feed_forward/
│   ├── cnn/
│   └── rnn/
│
├── nlp_core/
│   ├── embeddings/
│   ├── attention/
│   ├── transformers/
│   └── bert/
│
├── advanced_nlp/
│   ├── transfer_learning/
│   ├── prompt_engineering/
│   ├── peft/
│   └── llm/
│
├── multimodal/
│   ├── vision_language/
│   ├── rag/
│   ├── agents/
│   └── rlhf/
│
├── datasets/          # Sample datasets
├── utils/            # Helper functions
├── configs/          # Model configurations
└── assets/           # Images and diagrams
```

## 🚀 Recent Advances Covered

### 🔥 Hot Topics
- **Large Language Models**: GPT-4, Claude, LLaMA architectures
- **Multimodal AI**: Vision-language models and cross-modal reasoning
- **AI Agents**: Tool usage, planning, and autonomous systems
- **Alignment**: RLHF, constitutional AI, and safety considerations

### ⚡ Efficiency Techniques
- **Parameter-Efficient Fine-tuning**: LoRA, QLoRA, AdaLoRA
- **Quantization**: 8-bit and 4-bit model compression
- **Pruning and Distillation**: Model compression strategies
- **Mixed Precision Training**: FP16 and BF16 optimization

## 🎨 Interactive Features

- **Gradio Demos**: Test models with custom inputs
- **Weights & Biases Integration**: Experiment tracking
- **Model Comparisons**: Side-by-side performance analysis
- **Hyperparameter Sweeps**: Automated optimization

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### 📝 Content Contributions
- Add new notebook implementations
- Improve existing explanations
- Create visualization utilities
- Add real-world case studies

### 🐛 Bug Reports & Features
- Report issues or bugs
- Suggest new topics to cover
- Improve documentation
- Optimize existing code

### 📋 Contributing Guidelines
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Follow the notebook template format
4. Add comprehensive comments and documentation
5. Include requirements and setup instructions
6. Submit a pull request

## 📈 Learning Outcomes

After completing this refresher, you'll have:

- **Solid foundation** in neural network architectures
- **Practical experience** with modern NLP techniques
- **Understanding** of transformer-based models
- **Hands-on skills** with large language models
- **Knowledge** of multimodal AI systems
- **Familiarity** with AI agent architectures
- **Industry insights** on current best practices

## 🏆 Recommended Study Schedule

### 📅 4-Week Intensive
- **Week 1**: Fundamentals (Feed-forward, CNN, RNN)
- **Week 2**: NLP Core (Embeddings, Attention, Transformers)
- **Week 3**: Advanced NLP (Transfer Learning, LLMs)
- **Week 4**: Multimodal & Agents