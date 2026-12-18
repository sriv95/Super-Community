# Product Requirements Document: Super Community

Status: draft. Problem, vision, success criteria and scope are copied from the team's project proposal (261361 Assignment 1). Items marked TBD wait for the team and the client.

## Problem

ชุมชนท่องเที่ยวอยากมีเว็บไซต์ของตัวเองแต่ทำเองไม่ได้ และไม่มีช่องทางรวมร้านค้า ศูนย์เรียนรู้ และ Workshop ของชุมชนไว้ให้นักท่องเที่ยวดูและจองได้ในที่เดียว

## Vision

สำหรับร้านค้าในชุมชนที่อยากมีตัวตนออนไลน์แต่ทำเว็บไซต์เองไม่ได้ แพลตฟอร์มท่องเที่ยวชุมชนนี้คือแพลตฟอร์มที่รวมหลายชุมชน ที่ให้แต่ละชุมชนแสดงร้านค้าและสินค้า และรับลงทะเบียน Workshop ได้ในที่เดียว

## Product Goal

By the end of Release 2, community tourism groups that can't build their own website publish their shops, products and workshops on one shared platform, and tourists find them and register for a workshop from their phone in 5 minutes or less.

## Success metrics

Success criteria from the proposal:

- แพลตฟอร์มเปิดใช้งานจริง มีอย่างน้อย 1 ชุมชนนำร่อง ตรวจสอบจาก Dashboard
- ร้านใช้งานจริง อย่างน้อย 1 ร้าน มีเจ้าของและโพสต์สินค้าหรือ Workshop แล้ว
- นักท่องเที่ยวใช้งานได้ ลงทะเบียนบนมือถือเสร็จใน 5 นาที

3-5 metrics, each with a baseline, a target and a measurement method:

| Metric | Baseline (today) | Target (by Release 2) | How and when measured |
|---|---|---|---|
| Approved pilot communities live on the platform | 0 (the platform is not live yet) | ≥ 1 community approved and public | Count on the Super Admin dashboard, checked at the Release 1 review and again at the Release 2 review |
| Shops whose owner has posted a product or workshop | 0 (the platform is not live yet) | ≥ 1 shop | Shop list in the system, checked at the Release 1 and Release 2 reviews |
| Time for a tourist to register for a workshop on a phone | No online registration today (TBD: confirm the current way with the client) | ≤ 5 minutes | Timed test with the client on a phone, at the Release 2 review |

## Scope

Epics in priority order:

| Priority | Epic | Release |
|---|---|---|
| 1 | Community onboarding | Release 1 |
| 2 | Shop management | Release 1 |
| 3 | Product and workshop publishing | Release 1 |
| 4 | Workshop registration | Release 2 |
| 5 | Community statistics dashboard | Release 2 |

Out of scope:

- Online payment processing
- Online product ordering
- Native mobile application
