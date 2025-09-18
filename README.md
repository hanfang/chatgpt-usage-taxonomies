# ChatGPT Usage Taxonomies and Classification Prompts

This repository contains the taxonomies and classification prompts extracted from the research paper **"How People Use ChatGPT"** (NBER Working Paper No. 34255) available at: https://www.nber.org/papers/w34255

## Overview

The researchers developed comprehensive classification systems to analyze how people interact with ChatGPT. This repository includes the prompts and taxonomies used to classify conversations along multiple dimensions.

## Contents

### Classification Prompts

#### 1. Work vs Non-Work Classification (`A1_Work_NonWork_Classifier_Prompt.md`)
- Classifies messages as work-related (1) or non-work-related (0)
- Used to distinguish professional/employment contexts from personal use

#### 2. Intent Classification (`A2_Expressing_Asking_Doing_Classifier_Prompt.md`)
- Categorizes user messages into three fundamental intent types:
  - **Asking**: Seeking information or advice for better decision-making
  - **Doing**: Requesting ChatGPT to perform tasks or create output
  - **Expressing**: Statements that are neither asking for information nor task completion

#### 3. Conversation Topics Classification (`A3_Conversation_Topics_Classifier_Prompt.md`)
- Detailed classifier for 22 specific conversation topics including:
  - Writing assistance (editing, fiction, personal communication)
  - Technical help (programming, data analysis, math)
  - Practical guidance (how-to advice, tutoring, creative ideation)
  - Multimedia tasks (image creation/analysis)
  - Information seeking (specific facts, products, recipes)
  - Self-expression (chitchat, relationships, games)

### Taxonomy Data

#### 1. Conversation Topic Taxonomy (`Conversation Topic.csv`)
- Structured taxonomy of conversation topics organized into coarse categories:
  - **Writing**: Text creation and editing tasks
  - **Practical Guidance**: Instructions and advice
  - **Technical Help**: Programming, math, and data analysis
  - **Multimedia**: Image and media-related tasks
  - **Seeking Information**: Fact-finding and research
  - **Self-Expression**: Social and personal interactions

#### 2. Intent Taxonomy (`Intent (Asking:Doing:Expressing).csv`)
- Detailed taxonomy of the three-way intent classification system
- Provides comprehensive descriptions and examples for each intent category

## Research Context

This classification system was developed to analyze large-scale ChatGPT usage patterns and understand:
- How people integrate AI into their work and personal lives
- The distribution of different use cases and intents
- Patterns in human-AI interaction across various domains

## Usage

These prompts and taxonomies can be used for:
- **Research**: Analyzing conversational AI usage patterns
- **Product Development**: Understanding user needs and behaviors
- **Content Moderation**: Categorizing AI interactions
- **Academic Studies**: Replicating or extending the original research

## Citation

If you use these materials in your research, please cite the original paper:

```
"How People Use ChatGPT" (2025)
NBER Working Paper No. 34255
Available at: https://www.nber.org/papers/w34255
```

## File Structure

```
├── A1_Work_NonWork_Classifier_Prompt.md          # Work/non-work classification prompt
├── A2_Expressing_Asking_Doing_Classifier_Prompt.md # Intent classification prompt
├── A3_Conversation_Topics_Classifier_Prompt.md    # Topic classification prompt
├── Conversation Topic.csv                          # Topic taxonomy data
├── Intent (Asking:Doing:Expressing).csv           # Intent taxonomy data
└── README.md                                       # This file
```

## License

These materials are based on academic research. Please refer to the original paper for licensing and attribution requirements.