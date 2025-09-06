# LLM Book Recommender  using Text Embeddings with LangChain + Chroma

**A simple notebook-based recommender that suggests books using large language models.**


```python
# Example queries
query = "science and adventure books"
query = "sci-fi book"
query = "mythological book"

```

## Recomadation Book image 1
![App Screenshot](img/Screen1.png)

## Recomadation Book image 2
![App Screenshot](img/Screen2.png)

## Recomadation Book image 3
![App Screenshot](img/Screen3.png)

## Components.
pandas
numpy
matplotlib
seaborn
gradio
langchain_community.document_loaders.TextLoader, 
langchain_text_splitters.CharacterTextSplitter, 
langchain_huggingface.HuggingFaceEmbeddings, 
langchain_chroma.Chroma.

## Overview
This project contains a Jupyter notebook (`llm-book-recommedation.ipynb`) that demonstrates how to build a lightweight book-recommendation system using an LLM. The notebook includes data loading, preprocessing, prompt design, inference, and a few evaluation examples.

## Features
- Load and preprocess a small books dataset
- Craft prompts for a modern LLM to generate personalized recommendations
- Examples showing how to evaluate and refine prompts
- Tips for notebook hygiene and reproducible environments

## Quick start
 
1. Create a virtual environment and install dependencies:

``` bash
python conda create -p venv .llm_venv
conda activate llm_venv/
pip install -r requirements.txt
```

3. Run the notebook:

```bash
jupyter nootebook
Open `llm-book-recommedation.ipynb` and run the cells.

```
## 🚀 Deployment

This project uses Gradio for the user interface.


