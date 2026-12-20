---
title: "Blog 1 – Machine Learning trên AWS qua 3 tầng"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Machine Learning trên AWS qua 3 tầng

AI là một chủ đề quan trọng với nhiều doanh nghiệp. Bên cạnh việc sử dụng các công cụ có sẵn, tự xây dựng và triển khai một dự án AI giúp người học hiểu rõ hơn quá trình đưa mô hình vào ứng dụng thực tế.

AWS cung cấp nhiều dịch vụ AI và machine learning (ML). Có thể hình dung hệ sinh thái này qua ba tầng, từ dịch vụ tích hợp sẵn đến hạ tầng cho phép tùy biến sâu.

## 1. AI Services – Dịch vụ AI có sẵn

Tầng này phù hợp với nhà phát triển muốn bổ sung tính năng AI vào ứng dụng thông qua API.

- **Amazon Rekognition** hỗ trợ phân tích hình ảnh và video, bao gồm nhận diện đối tượng và kiểm duyệt nội dung.
- **Amazon Comprehend** hỗ trợ phân tích cảm xúc và trích xuất thực thể, cụm từ quan trọng từ văn bản.
- **Amazon Translate** cung cấp khả năng dịch máy giữa các ngôn ngữ.
- **Amazon Polly** chuyển văn bản thành giọng nói.
- **Amazon Transcribe** chuyển giọng nói thành văn bản.
- **Amazon Bedrock** cung cấp quyền truy cập các mô hình nền tảng qua API và công cụ để xây dựng ứng dụng AI tạo sinh, bao gồm chatbot và ứng dụng RAG.

## 2. ML Services – Xây dựng, huấn luyện và triển khai

Khi bài toán cần mô hình tùy chỉnh, **Amazon SageMaker AI** hỗ trợ nhiều giai đoạn trong vòng đời ML.

- **Chuẩn bị dữ liệu** — SageMaker Data Wrangler hỗ trợ khám phá và biến đổi dữ liệu. Ground Truth hỗ trợ gắn nhãn dữ liệu.
- **Xây dựng và huấn luyện** — Môi trường notebook và các công việc huấn luyện được quản lý giúp nhóm thử nghiệm mô hình trên hạ tầng tính toán phù hợp.
- **Triển khai và giám sát** — SageMaker AI hỗ trợ triển khai mô hình để suy luận. Việc theo dõi chất lượng dữ liệu và mô hình giúp phát hiện thay đổi khi vận hành. AWS cho biết Model Monitor không còn mở cho khách hàng mới.

## 3. ML Frameworks & Infrastructure – Framework và hạ tầng

Tầng này phù hợp khi nhóm cần kiểm soát sâu hơn môi trường huấn luyện hoặc suy luận.

- **Framework** — PyTorch, TensorFlow và JAX là các lựa chọn phổ biến. AWS cung cấp các tài nguyên như Deep Learning AMIs và Deep Learning Containers để hỗ trợ triển khai môi trường.
- **GPU** — Các dòng Amazon EC2 có GPU NVIDIA phục vụ nhiều nhu cầu huấn luyện và suy luận.
- **AWS Trainium** — Chip do AWS thiết kế cho các tác vụ huấn luyện và phục vụ mô hình.
- **AWS Inferentia** — Chip do AWS thiết kế tập trung vào suy luận.

Hiệu năng và chi phí phụ thuộc vào mô hình, khối lượng công việc và cấu hình sử dụng.

## Kết luận

Nếu cần tích hợp nhanh một tính năng AI, hãy bắt đầu bằng dịch vụ có sẵn. Khi cần xây dựng mô hình riêng, SageMaker AI là một lựa chọn để quản lý quy trình. Với nhu cầu kiểm soát hạ tầng sâu hơn, nhóm có thể cân nhắc framework và tài nguyên tính toán phù hợp.

## Tài liệu tham khảo

- [AWS – Choosing an AWS machine learning service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/ml-guide.html)
- [AWS – Choosing a generative AI service](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/genai-guide.html)
- [Amazon SageMaker Model Monitor – Data quality](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-data-quality.html)