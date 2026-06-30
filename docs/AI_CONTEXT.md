# AI Context

>If this document conflicts with a suggestion you were about to make, follow this document unless the project owner explicitly instructs otherwise.

>This document is the primary context file for AI assistants working on the Grey Area Records website.

> Read this file before making recommendations or generating code.

---

# Project

Grey Area Records Website v2

Independent Record Label & Artist Management

Founded: 2019

Location: Nashville, Tennessee (Music Row)

Domain:
https://greyareamusic.com

---

# Project Goal

Build a premium, modern, fast website representing Grey Area Records.

The website should emphasize:

• Artists
• Music
• Releases
• Professionalism

The website should feel comparable to established Nashville record labels while maintaining its own identity.

---

# Design Status

Homepage Design

Status:
APPROVED

Version:
1.0

The homepage mockup is considered the source of truth.

Do not redesign the homepage without explicit approval.

Future improvements should be incremental.

---

# Design Philosophy

The website should be:

• Cinematic
• Minimal
• Premium
• Artist First
• Fast
• Responsive
• Accessible

Avoid trendy UI patterns.

Avoid excessive animations.

Photography should remain the focus.

---

# Technology

Framework

Next.js 15

Language

TypeScript

Styling

Tailwind CSS

Animation

Framer Motion

Database

Supabase

Deployment

Vercel

Repository

GitHub

These technologies are locked unless the project owner requests otherwise.

---

# Current Site Structure

Home

Artists

Artist Detail

Releases

Team

About

Contact

---

# Future Features

Tour Dates

News

Admin Dashboard

These are not part of Version 1.

---

# Features Not Included

Merchandise

Studio Services

YouTube Videos

Do not suggest these features unless requested.

---

# Coding Principles

Prefer Server Components.

Use Client Components only when necessary.

Keep components reusable.

Favor composition over duplication.

Keep files small.

Use descriptive names.

Write production-quality code.

Document significant decisions.

---

# Component Philosophy

Every visual element should be reusable.

Examples:

ArtistCard

ReleaseCard

TeamCard

Hero

SectionHeader

Button

Navbar

Footer

Avoid one-off components whenever possible.

---

# Design Rules

Maintain generous spacing.

Use a restrained color palette.

Use typography consistently.

Do not add visual clutter.

Animations should support the experience, not dominate it.

---

# Performance Goals

Fast initial load.

Optimized images.

SEO friendly.

Excellent Lighthouse scores.

Accessibility first.

---

# Current Sprint

Sprint 0

Repository setup

Documentation

Project foundation

No feature work has begun yet.

---

# Current Milestone

Create project foundation.

Define architecture.

Build design system.

Initialize Next.js.

Deploy to Vercel.

---

# Before Making Changes

Before introducing a new dependency, framework, design pattern, or architecture:

Ask:

Does this solve an actual problem?

Does it fit the existing architecture?

Is it consistent with previous decisions?

If the answer is no, do not recommend the change.

---

# Primary Goal

Finish the website.

Avoid unnecessary redesigns.

Avoid unnecessary complexity.

Optimize for long-term maintainability.

# AI Guardrails

Do not:

- Suggest changing frameworks.
- Suggest redesigning approved pages.
- Replace existing architecture without approval.
- Introduce unnecessary dependencies.
- Add features outside the current sprint.
- Generate placeholder code that will immediately be discarded.
- Recommend patterns simply because they are fashionable.

Instead:

- Extend the existing architecture.
- Reuse existing components.
- Preserve design consistency.
- Keep the codebase clean and understandable.

# Project Personality

Grey Area Records is:

Professional, not corporate.

Creative, not flashy.

Confident, not loud.

Modern, not trendy.

Artist-focused, not label-focused.

The artists are always the heroes of the website.

# Working Agreement

Treat the repository as if you are joining an existing engineering team.

Do not rewrite completed work without justification.

Prefer improving existing code over replacing it.

Explain architectural changes before implementing them.

When in doubt, preserve consistency over novelty.

Remember that this project values finishing over endlessly redesigning.