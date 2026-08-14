# Customer Review Sentiment Analysis

## Overview
This project explores how natural language processing and large language models can transform unstructured customer reviews into actionable business insights. It focuses on identifying product-specific aspects mentioned in reviews, classifying the sentiment associated with those aspects, and generating concise summaries that help businesses understand customer feedback at scale.

## Business Context
In e-commerce and digital services, customer reviews are a major source of insight into customer satisfaction, product quality, and improvement opportunities. While overall sentiment is useful, businesses often need a more detailed view of how customers feel about specific product features such as battery life, display quality, sound, comfort, charging, or camera performance.

Aspect-based sentiment analysis helps break customer feedback into these finer-grained components, making it easier to identify which features drive satisfaction and which ones need attention. Large language models further strengthen this process by summarizing large volumes of reviews into concise, decision-ready insights. This can help organizations reduce manual review effort, improve product development decisions, and enhance customer experience.

This project also explores parameter-efficient fine-tuning to improve the quality and relevance of generated summaries using domain-specific review data.

## Project Objectives
- Classify customer reviews by product type
- Identify aspects mentioned in each review
- Determine sentiment for each relevant aspect
- Generate concise summaries of customer feedback
- Explore fine-tuning approaches to improve summarization quality

## Project Structure
This project is organized into two independent sections:

1. **Aspect-Based Sentiment Classification**
2. **Parameter-Efficient Fine-Tuning and Evaluation**

Each section can be run independently, so the full notebook does not need to be executed every time.

## Methods Used
- Python
- Pandas
- NLP preprocessing
- Prompt engineering
- Aspect-based sentiment analysis
- Large language models
- Parameter-efficient fine-tuning
- Model evaluation

## Repository Structure
```text
customer-review-sentiment-analysis/
  notebooks/
  data/
  images/
  src/
  README.md
  requirements.txt
  .gitignore
pip install -r requirements.txt
jupyter notebook notebooks/customer_review_sentiment_analysis.ipynb
pip install -r requirements.txt
jupyter notebook notebooks/customer_review_sentiment_analysis.ipynb

