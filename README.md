# ExieCare

ExieCare is a digital health companion application designed to help UK patients better understand healthcare correspondence, manage important appointments, and feel more confident navigating their care journey.

The application focuses on clarity, accessibility, and practical support. It is not intended to replace clinical advice. Instead, it provides a calm, structured digital experience for users who may need help organising health-related information and understanding next steps.

---

## Project Purpose

Healthcare information can often feel fragmented, formal, and difficult to act on. Patients may receive letters, appointment details, follow-up instructions, or policy information without always having a clear way to understand what it means or what they need to do next.

ExieCare explores how a modern web application could support users by:

- Making healthcare correspondence easier to understand
- Helping users keep track of appointments and key dates
- Providing clear, plain-English explanations of rights and next steps
- Reducing anxiety through simple, accessible design
- Creating a foundation for future AI-assisted patient support features

This project was built as a portfolio application to demonstrate product thinking, frontend implementation, UX awareness, and software architecture in a healthcare-adjacent context.

---

## Target Users

ExieCare is designed for UK patients and carers who may need support managing healthcare-related tasks and correspondence.

Typical users could include:

- Patients managing NHS or private healthcare appointments
- People who receive complex medical letters or administrative correspondence
- Carers supporting family members with healthcare tasks
- Users who need clear reminders, dates, and explanations in one place
- People who benefit from accessible, plain-English digital services

---

## Key Features

### Healthcare Correspondence Support

The application is designed around the idea that users may need help understanding letters, messages, or appointment-related information.

Future versions could support document upload, summarisation, plain-English explanations, and action extraction.

### Appointment and Date Management

ExieCare provides a foundation for helping users manage important healthcare dates, such as appointments, follow-ups, deadlines, and reminders.

### Patient Rights and Guidance

The product includes a rights-focused design direction, using calm informational sections to help users understand where they may need to take action or seek further support.

### Accessible Public Pages

The application includes public-facing legal and information pages such as:

- Terms of Service
- Privacy Policy
- Cookie Policy
- Accessibility Statement

These pages are written in clear language and structured for readability.

### Calm Healthcare-Focused UI

The visual design uses a soft, accessible colour palette intended to feel supportive rather than clinical or overwhelming.

Core brand colours include:

- Soft pink for primary actions and gentle urgency
- Charcoal for strong accessible typography
- Alabaster for a calm background
- Plum, sky, sage, and peach tones for informational states

---

## Technology Stack

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS

### Application Structure

- App Router structure
- Component-based UI
- Public marketing and legal pages
- Strong focus on accessibility, readability, and responsive design

### Design Principles

- Mobile-first layouts
- Clear page hierarchy
- Accessible colour contrast
- Simple language
- Calm user experience
- Reusable UI components

---

## Architecture Overview

ExieCare is structured as a modern web application with a public-facing marketing layer and a foundation for future authenticated user functionality.

At a high level, the application includes:

```text
User Browser
    |
    v
Next.js Frontend
    |
    |-- Public pages
    |-- Legal and policy pages
    |-- Marketing content
    |-- Future authenticated app areas
    |
    v
Future Backend/API Layer
    |
    |-- User records
    |-- Appointment data
    |-- Reminder services
    |-- AI-assisted correspondence support
```

The current implementation focuses on building a strong frontend and product foundation before expanding into backend services and AI-assisted workflows.

---

## Accessibility Considerations

Accessibility is an important part of the product direction.

The application aims to follow practical accessibility principles, including:

- Clear heading structure
- Readable text sizes
- Strong colour contrast
- Keyboard-friendly navigation
- Plain-English content
- Responsive layouts for mobile and desktop
- Avoiding unnecessary visual complexity

The Accessibility Statement explains the intended accessibility approach and gives users a way to raise issues.

---

## Privacy and Safety Considerations

ExieCare is designed for a sensitive domain, so privacy and user trust are central to the product direction.

The application is positioned carefully as a support and organisation tool, not a medical diagnosis service.

Important principles include:

- Clear privacy expectations
- Plain-language legal pages
- No claim to replace professional medical advice
- Future handling of health-related data with strong security controls
- Transparent boundaries around AI-assisted functionality

---

## What This Project Demonstrates

This project demonstrates the ability to:

- Shape an idea into a coherent digital product
- Design for a real-world user problem
- Build a modern frontend using Next.js, React, TypeScript, and Tailwind CSS
- Create accessible, readable public pages
- Think through privacy, safety, and legal positioning
- Build with future backend and AI capability in mind
- Apply product, UX, and architecture thinking to a healthcare-adjacent use case

---

## Current Status

ExieCare is currently a portfolio-stage application.

The current focus is on:

- Public-facing website structure
- Brand and visual identity
- Legal and policy pages
- Core product positioning
- Accessibility-first page design
- Preparing the foundation for future application features

Planned future enhancements include:

- User accounts
- Secure document upload
- Appointment and reminder management
- AI-assisted healthcare letter explanation
- Action extraction from correspondence
- Personal dashboard for important healthcare tasks
- Notification and reminder workflows

---

## Project Goals

The long-term goal for ExieCare is to become a trusted digital companion that helps users make sense of healthcare admin and manage important care-related tasks more confidently.

From a technical perspective, the project provides a strong foundation for exploring:

- Healthcare-focused user experience design
- Secure handling of sensitive information
- AI-assisted document understanding
- Reminder and notification workflows
- Patient-centred digital product design
- Scalable web application architecture

---

## Screenshots

Screenshots can be added here as the application design evolves.

Suggested screenshots:

- Homepage
- Login or onboarding screen
- Dashboard concept
- Appointment management screen
- Policy or accessibility page

```markdown
![ExieCare homepage](./public/screenshots/homepage.png)
![ExieCare dashboard](./public/screenshots/dashboard.png)
```

---



---

## Disclaimer

ExieCare is a portfolio project and proof-of-concept application.

It is not a medical device, does not provide medical diagnosis, and should not be used as a substitute for advice from qualified healthcare professionals.

Users should always contact a healthcare professional, NHS service, or emergency service where appropriate.

---

## Author

Built by Emmanuel Olawale as a portfolio project exploring digital health, patient support, accessible product design, and modern web application architecture.

Portfolio: emmanuelolawale.com

---

## Licence

This project is currently intended for portfolio and demonstration purposes.

A licence can be added depending on whether the repository will be open-source, private, or shared for review only.
