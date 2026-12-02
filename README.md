# VBSPU PYQ Hub

<div align="center">

<img src="public/vbspupyqhub.png" alt="VBSPU PYQ Hub logo" width="140" />

### A free, organized exam-preparation platform for VBSPU students

[Live Website](https://www.vbspu-pyq-hub.online) · [About](https://www.vbspu-pyq-hub.online/about) · [Browse Papers](https://www.vbspu-pyq-hub.online/semesters)

![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-20232A?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![Firebase](https://img.shields.io/badge/Firebase-Firestore-FFCA28?logo=firebase)

</div>

## Overview

**VBSPU PYQ Hub** is a student-focused web platform that makes previous year question papers easy to find, browse, and download. It is built specifically around the academic structure of **Veer Bahadur Singh Purvanchal University (VBSPU)**, with resources organized across all 8 semesters and 37 subject entries.

What began as a small resource-sharing idea has evolved into a continuously maintained, live academic platform that serves real students during regular semesters and high-demand exam preparation periods.

---

## Real Production Impact

This is a production application used by real VBSPU students, not a local demo or prototype.

| Real metric | Scale |
|---|---:|
| Monthly visitors | **2.5K+** |
| Monthly page views | **20,000+** |
| Academic coverage | **8 semesters** |
| Subject coverage | **37 subject entries** |
| Monthly PDF downloads | **25K+** |
| Production releases | **3 major versions** |

Traffic has remained especially relevant to students preparing for exams across the VBSPU campus community. The platform is actively used for discovering semester-wise papers and subject-wise study resources.

> These are real usage statistics. They demonstrate that VBSPU PYQ Hub is a deployed, maintained, and genuinely used student resource.

---

## The Evolution: Three Major Versions

The project has been maintained and improved continuously for **over one year**, with three major versions. Each version represents a meaningful step forward in design, architecture, usability, or product maturity.

### Version 1 — Foundation

- Established the core mission of centralizing VBSPU previous year papers
- Introduced basic resource discovery for students
- Validated demand from the campus community

### Version 2 — Structured Growth

- Expanded the archive and subject coverage
- Improved navigation and semester-based organization
- Increased reliability and resource accessibility
- Refined the user experience based on actual student usage

### Version 3 — Current Production Platform

The current version is a complete modern rebuild using Next.js, React, and TypeScript.

- Redesigned the experience around fast and deliberate exam preparation
- Added a modern, responsive, accessible interface
- Built a complete semester → subject → paper browsing flow
- Introduced Firebase-backed archive retrieval
- Added secure Razorpay support payments
- Improved SEO, metadata, social previews, and discoverability
- Added contact and newsletter integrations
- Preserved legacy URLs to avoid breaking existing links
- Added analytics to understand real traffic and improve the platform

This three-version journey reflects practical product evolution: identifying real user needs, launching, observing traffic, rebuilding for maintainability, and continuously improving the live experience.

---

## Key Features

- Semester-wise academic navigation across 8 semesters
- Subject-wise previous year paper discovery
- Direct PDF access through the Firebase-backed archive
- 25K+ monthly PDF downloads
- Responsive interface for mobile, tablet, and desktop
- Modern dark UI with accessible controls and keyboard navigation
- Dedicated pages for study materials, contact, support, and privacy
- Legacy route compatibility for older shared links
- Razorpay support checkout with server-side payment verification
- Server-side contact handling and newsletter subscriptions
- Search-engine-ready metadata, Open Graph tags, and structured organization data
- Vercel analytics integration for usage insights

---

## Platform Architecture

```text
Student
  |
  v
Next.js App Router
  |
  +-- Semester / Subject / Paper Browsing
  +-- Server Route Handlers
  |     +-- Contact
  |     +-- Razorpay Order Creation
  |     +-- Payment Verification
  |
  +-- Firebase Firestore
  |     +-- Semester
  |     +-- Subject
  |     +-- Year
  |     +-- Title
  |     +-- PDF URL
  |
  +-- EmailJS / Web3Forms / Razorpay
```

---

## Technology Stack

| Area | Technology |
|---|---|
| Framework | Next.js 16 App Router |
| UI | React 19 |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 4 |
| Archive | Firebase Firestore |
| Payments | Razorpay |
| Contact | EmailJS server route |
| Newsletter | Web3Forms |
| Analytics | Vercel Analytics |
| Deployment | Render / Next.js production server |

---

## Routes

| Route | Purpose |
|---|---|
| `/` | Platform landing page |
| `/about` | Project purpose and maintainers |
| `/semesters` | Browse all 8 semesters |
| `/subjects?semester=1` | Browse subjects in a semester |
| `/papers?semester=1&subject=fec` | Browse and access subject papers |
| `/materials` | Study materials |
| `/contact` | Contact form |
| `/support` | Optional Razorpay support |
| `/privacy` | Privacy policy |

Existing `.html` routes are redirected to the corresponding App Router routes so that older campus shares and bookmarks continue to work.

---

## Getting Started

### Requirements

- Node.js 20.19 or newer
- npm
- Firebase project credentials
- Optional integration credentials for EmailJS, Web3Forms, and Razorpay

### Installation

```bash
git clone https://github.com/Vaibhav-221/VBSPU-PYQ-Hub.git
cd VBSPU-PYQ-Hub
npm install
```

### Environment Configuration

Create `.env.local` in the project root:

```bash
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=

EMAILJS_PUBLIC_KEY=
EMAILJS_SERVICE_ID=
EMAILJS_TEMPLATE_ID=
EMAILJS_PRIVATE_KEY=

NEXT_PUBLIC_WEB3FORMS_ACCESS_KEY=

RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
```

Firebase archive documents should contain:

```text
semester
subject
year
title
url
```

Server-only credentials must never use a `NEXT_PUBLIC_` prefix.

### Development

```bash
npm run dev
```

Open `http://localhost:3000`.

### Verification

```bash
npm run typecheck
npm run lint
npm run build
npm start
```

---

## Deployment

The repository includes `render.yaml` for deployment as a Render Web Service.

```text
Build Command: npm ci && npm run build
Start Command: npm start
Root Directory: repository root
```

Configure the required environment variables in the deployment dashboard and use HTTPS for all production integrations.

---

## Maintenance and Ownership

VBSPU PYQ Hub is designed, built, and maintained by **Vaibhav Singh**. It has been continuously maintained through design iterations, dependency upgrades, integration changes, content updates, and live production fixes.

Vansh Gupta has supported the platform.

The project reflects a full product lifecycle: research, implementation, deployment, monitoring real usage, iterative redesign, maintenance, and community-oriented improvement.

---

## Upcoming Plans

VBSPU PYQ Hub is planned to evolve into a complete, community-supported academic resource platform.

- **Role-Based Authentication**
  - Add secure student and administrator accounts
  - Restrict submission, moderation, and publishing actions by user role
  - Build separate dashboards for students and administrators

- **Community PYQ Submission and Approval System**
  - Enable authenticated students to upload previous year question papers
  - Collect metadata including semester, subject, academic year, exam type, and file source
  - Require administrator review before public publication
  - Automatically publish a submission after approval and prevent duplicate uploads
  - Track submissions with statuses such as Pending, Approved, Rejected, and Published

- **AI-Powered Study Assistant**
  - Introduce a chatbot with context for a student's semester and subject
  - Provide explanations, answer guidance, revision suggestions, and concept summaries
  - Support source-linked responses based on uploaded PYQs and approved study materials
  - Clearly identify AI-generated guidance and avoid presenting it as an official university answer

- **Expanded Study Resource Library**
  - Add organized notes, revision sheets, practical files, lab manuals, textbooks, and video resources
  - Allow community uploads under the same moderation and approval workflow
  - Improve categorization by semester, subject, topic, and resource type

- **Advanced Search and Personalization**
  - Add full-text search, filters, sorting, and duplicate detection across the archive
  - Let students save papers, follow subjects, and maintain a personalized revision list
  - Recommend relevant PYQs and study materials based on academic year and study activity

- **Platform Reliability and Growth**
  - Expand verified paper coverage and improve archive metadata quality
  - Strengthen mobile performance, accessibility, security, analytics, and moderation tools

