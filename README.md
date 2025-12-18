# Serverless-Sentiment-Analysis-using-Amazon-SageMaker-Hugging-Face

This project demonstrates how to deploy a Hugging Face sentiment analysis model on Amazon SageMaker Serverless Inference and perform real-time text classification with low latency and automatic scaling.

The model used is distilbert-base-uncased-finetuned-sst-2-english, which classifies text as POSITIVE or NEGATIVE.

# Features

 Serverless inference (no instance management)

 Hugging Face Transformers integration

 Real-time sentiment prediction

 Latency measurement

 Automatic endpoint cleanup

 Cost-efficient and scalable

 # Model Details

Model Name: distilbert-base-uncased-finetuned-sst-2-english

Task: Text Classification (Sentiment Analysis)

Framework: PyTorch

Transformers Version: 4.26

Deployment Type: SageMaker Serverless Inference

# Prerequisites

Before running this project, ensure:

AWS account with SageMaker access

IAM role with SageMaker permissions

AWS credentials configured (aws configure)

Python 3.9+

# 📦 Installation

pip install sagemaker transformers

# Sample Output
"This product is amazing" → POSITIVE

"Worst experience ever" → NEGATIVE

"It is okay, not bad" → POSITIVE

"I will never buy this again" → NEGATIVE

