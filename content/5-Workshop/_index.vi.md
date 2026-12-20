---
title: "Workshop"
date: 2026-12-04
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Workshop PulseFit

Workshop giới thiệu hệ thống quản lý phòng gym PulseFit và trình bày tài liệu dự án theo từng phần.

## Mục tiêu

- Giới thiệu ứng dụng và các thành phần chính.
- Trình bày phần chuẩn bị và tài liệu dự án.
- Theo dõi các phần theo thứ tự.
- Xem kết quả và phần dọn dẹp cuối workshop.

## Nội dung

1. [Tổng quan Workshop]({{< relref "5.1-Workshop-overview/_index.vi.md" >}})
2. [Chuẩn bị]({{< relref "5.2-Prerequiste/_index.vi.md" >}})
3. [Mạng]({{< relref "5.3-Network-Security/_index.vi.md" >}})
4. [Cơ sở dữ liệu và lưu trữ]({{< relref "5.4-Database-Storage/_index.vi.md" >}})
5. [ECS và CI/CD]({{< relref "5.5-ECS-CICD/_index.vi.md" >}})
6. [Tầng biên và giám sát]({{< relref "5.6-Edge-Monitoring/_index.vi.md" >}})
7. [Dọn dẹp tài nguyên]({{< relref "5.7-Cleanup/_index.vi.md" >}})

## Truy cập PulseFit

- [Mở Web Admin](http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/login)

Để chạy ứng dụng Flutter trên Chrome, mở PowerShell trong thư mục `mobile-app` của dự án và chạy

```powershell
flutter run -d chrome --dart-define=API_BASE_URL=http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com
```
