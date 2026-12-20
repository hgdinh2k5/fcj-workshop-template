---
title: "Workshop"
date: 2026-12-04
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# PulseFit Workshop

This workshop presents the PulseFit Gym Management System and documents the project through a series of bilingual chapters.

## Workshop goals

- Introduce the application and its main components.
- Present the preparation and project documentation.
- Follow the workshop chapters in order.
- Review the final results and the cleanup chapter.

## Chapters

1. [Workshop overview]({{< relref "5.1-Workshop-overview/_index.md" >}})
2. [Prerequisites]({{< relref "5.2-Prerequiste/_index.md" >}})
3. [Network]({{< relref "5.3-Network-Security/_index.md" >}})
4. [Database and storage]({{< relref "5.4-Database-Storage/_index.md" >}})
5. [ECS and CI/CD]({{< relref "5.5-ECS-CICD/_index.md" >}})
6. [Edge and monitoring]({{< relref "5.6-Edge-Monitoring/_index.md" >}})
7. [Resource cleanup]({{< relref "5.7-Cleanup/_index.md" >}})

## Access PulseFit

- [Open Web Admin](http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com/login)

To run the Flutter app in Chrome, open PowerShell in the project's `mobile-app` directory and run

```powershell
flutter run -d chrome --dart-define=API_BASE_URL=http://pulsefit-alb-607758148.ap-southeast-2.elb.amazonaws.com
```
