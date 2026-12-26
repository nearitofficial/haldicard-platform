# Haldi Card — Digital Wedding & Haldi Invitation Platform

<p align="center">
  <a href="https://haldicard.com"><img src="https://img.shields.io/badge/Live_Platform-haldicard.com-BE123C?style=for-the-badge&logo=google-chrome&logoColor=white" alt="haldicard.com" /></a>
  <img src="https://img.shields.io/badge/Frontend-React%20%7C%20Vite%20%7C%20Tailwind-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Backend-Express%20%7C%20PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
</p>

> **Showcase Notice:** This repository serves as the public project overview and technical showcase for **Haldi Card** ([haldicard.com](https://haldicard.com)). Application source code is kept private.

---

## Overview

**Haldi Card** ([haldicard.com](https://haldicard.com)) is India's dedicated digital Haldi, Mehndi, Sangeet, and wedding invitation web platform. Instead of static PDFs or compressed videos, every celebration receives a complete, mobile-first invitation website shared via a single memorable link—complete with 3D reveal animations, Google Maps directions, live guest RSVPs, and instant WhatsApp sharing.

## Key Features

- **Interactive 3D Wax Seal Reveal:** Editorial ruby & warm ivory opening animation tailored for mobile-first viewing.
- **Complete Ceremony Itinerary:** Dedicated schedules, dress codes, and Google Maps venue navigation for Haldi, Mehndi, Sangeet, Baraat, and Reception.
- **Real-Time RSVP & Guest Portal:** Live attendance tracking, guest count breakdowns, and instant host updates.
- **Family Spotlight & Dynamic Typography:** Curated wedding themes with on-demand custom font loading for fast initial paint.
- **WhatsApp OTP & Live Payments:** Automated WhatsApp OTP verification, guest notifications, and Razorpay payment integration.
- **SEO & LLM Discoverability:** Static prerendering, rich Open Graph metadata, PWA manifest, and `llms.txt` documentation endpoints.

## Architecture Highlights

- **Editorial Design System:** Mobile-first typography (`Newsreader` + native OS UI stack), 44px+ touch targets, and WCAG-focused contrast across web and PWA modes.
- **Full-Stack Containerization:** Express 5 API backed by PostgreSQL 17, packaged in multi-stage Docker images with native health checks and Traefik HTTPS routing.
- **Companion Experiences:** Modular architecture designed to support mobile companion and real-time reel/video asset workflows.

## Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite, Tailwind CSS, Radix UI Primitives, Framer Motion, tsParticles |
| **Backend** | Node.js, Express 5, JWT Auth, Bcrypt |
| **Database** | PostgreSQL 17 |
| **Integrations** | Razorpay Payments, WhatsApp OTP & Notifications, Google Maps |
| **DevOps** | Docker, Docker Compose, Traefik Reverse Proxy, Prerendering Pipeline |

---

*Built and maintained by **Vikash Dangi** ([@nearitofficial](https://github.com/nearitofficial)) — [haldicard.com](https://haldicard.com)*
