---
title: "Blog 1 – Machine Learning on AWS in Three Layers"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Machine Learning on AWS in Three Layers

AI is an important topic for many businesses. Alongside using existing tools, building and deploying an AI project helps learners understand how models become part of real applications.

AWS offers a range of AI and machine learning (ML) services. The ecosystem can be viewed in three layers, from ready-to-use services to infrastructure that allows deeper customization.

## 1. AI Services

This layer suits developers who want to add AI features to applications through APIs.

- **Amazon Rekognition** supports image and video analysis, including object detection and content moderation.
- **Amazon Comprehend** supports sentiment analysis and extraction of entities and key phrases from text.
- **Amazon Translate** provides machine translation between languages.
- **Amazon Polly** converts text to speech.
- **Amazon Transcribe** converts speech to text.
- **Amazon Bedrock** provides API access to foundation models and tools for building generative AI applications, including chatbots and RAG applications.

## 2. ML Services – Build, train and deploy

When a problem calls for a custom model, **Amazon SageMaker AI** supports several stages of the ML lifecycle.

- **Data preparation** — SageMaker Data Wrangler helps explore and transform data. Ground Truth supports data labeling.
- **Build and train** — Managed notebooks and training jobs help teams experiment with models using suitable compute resources.
- **Deploy and monitor** — SageMaker AI supports model deployment for inference. Monitoring data and model quality helps detect changes in operation. AWS notes that Model Monitor is no longer open to new customers.

## 3. ML Frameworks & Infrastructure

This layer suits teams that need more control over training or inference environments.

- **Frameworks** — PyTorch, TensorFlow and JAX are common options. AWS provides resources such as Deep Learning AMIs and Deep Learning Containers to help set up environments.
- **GPUs** — Amazon EC2 instances with NVIDIA GPUs support a range of training and inference workloads.
- **AWS Trainium** — AWS-designed chips for training and serving models.
- **AWS Inferentia** — AWS-designed chips focused on inference.

Performance and cost depend on the model, workload and configuration.

## Conclusion

Ready-to-use services are a starting point for quickly integrating AI features. SageMaker AI is an option for managing the development of custom models. Teams needing deeper infrastructure control can consider suitable frameworks and compute resources.

## References

- [AWS – Choosing an AWS machine learning service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/ml-guide.html)
- [AWS – Choosing a generative AI service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html)
- [Amazon SageMaker Model Monitor – Data quality](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-data-quality.html)