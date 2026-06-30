# Architecture

## Purpose

This document describes the technical architecture for the Grey Area Records website. It defines the expected structure and implementation approach for a production-quality Next.js 15 App Router application using React, TypeScript, Tailwind, Framer Motion, Supabase, GitHub, and Vercel.

The architecture should support a dark cinematic, minimal, artist-first website while remaining maintainable, accessible, performant, and ready for future expansion.

## Table of Contents

- Overview
- Folder Structure
- Routing
- Server Components
- Client Components
- Reusable Components
- Supabase Integration
- Image Optimization
- SEO
- Metadata
- Performance
- Accessibility
- Deployment on Vercel
- Architectural Principles

## Overview

Grey Area Records should be built as a Next.js 15 App Router project. The application should use React Server Components by default, add Client Components only where browser interactivity is required, and keep shared UI, layout, data access, and domain logic organized in predictable folders.

The website is primarily a public-facing content and brand experience. The architecture should therefore prioritize fast page loads, clean routing, strong metadata, optimized images, accessible markup, and a content model that can grow with artists, releases, team members, and future features.

## Folder Structure

The project should use the Next.js `app/` directory for routes, layouts, loading states, error boundaries, and route-level metadata. Supporting code should remain outside `app/` unless it is directly tied to routing.

Recommended structure:

```text
app/
  layout.tsx
  page.tsx
  artists/
    page.tsx
    [slug]/
      page.tsx
  releases/
    page.tsx
  team/
    page.tsx
  about/
    page.tsx
  contact/
    page.tsx

components/
  ui/
  layout/
  sections/
  artists/
  releases/
  team/
  contact/

hooks/
lib/
public/
supabase/
types/
docs/
```

The existing documentation and component folders should remain aligned with this structure:

- `app/` contains route segments, pages, layouts, metadata, and route-specific loading or error UI.
- `components/ui/` contains generic reusable primitives such as buttons, links, cards, form controls, modals, and badges.
- `components/layout/` contains site-level layout components such as header, navigation, footer, and page shells.
- `components/sections/` contains reusable page sections used across routes.
- `components/artists/`, `components/releases/`, `components/team/`, and `components/contact/` contain domain-specific presentation components.
- `lib/` contains shared utilities, Supabase clients, data access helpers, SEO helpers, and configuration.
- `types/` contains shared TypeScript types and generated Supabase database types.
- `hooks/` contains reusable React hooks for Client Components.
- `public/` contains static assets that do not require runtime processing.
- `supabase/` contains Supabase configuration, migrations, seed files, and related project resources.
- `docs/` contains project documentation and decision records.

## Routing

Routing should use the Next.js App Router file-system model. Each route should be represented by a folder in `app/`, with `page.tsx` defining the route UI and `layout.tsx` defining shared layout where needed.

Approved primary routes:

- `/`
- `/artists`
- `/artists/[slug]`
- `/releases`
- `/team`
- `/about`
- `/contact`

Future routes such as `/tour-dates`, `/news`, and admin-related routes should not be added until approved and prioritized.

Dynamic routes should use stable slugs from the content model. Artist detail pages should be implemented as `/artists/[slug]` so each artist can have a unique, shareable, search-indexable page.

## Server Components

Next.js App Router uses Server Components by default. Most route pages, layouts, and static content sections should remain Server Components.

Server Components should be used for:

- Fetching public artist, release, team, and site content.
- Rendering static or mostly static page structure.
- Reading environment variables that must not be exposed to the browser.
- Preparing route-level data before it reaches interactive UI.
- Reducing client-side JavaScript for content-heavy pages.

Server Components should not use browser-only APIs, React state hooks, event handlers, or client-only libraries. When interactivity is needed, the interactive portion should be moved into a dedicated Client Component.

## Client Components

Client Components should be used intentionally and marked with the `"use client"` directive at the top of the file.

Client Components are appropriate for:

- Menus and mobile navigation.
- Interactive filters, tabs, accordions, or carousels.
- Forms with client-side validation or progressive interaction.
- Framer Motion animations that require browser execution.
- Components that use React state, effects, refs, or browser APIs.

Client boundaries should be kept as small as practical. A full page should not become a Client Component simply because one section needs interactivity. Instead, keep the page as a Server Component and compose in a smaller Client Component.

## Reusable Components

The component architecture should be modular and domain-aware.

Reusable primitives should live in `components/ui/`. These components should be visually consistent, accessible, and flexible enough to support the approved design system.

Layout components should live in `components/layout/` and should handle site-level structure rather than domain-specific content.

Domain components should live in their matching feature folders:

- Artist cards, artist hero sections, and artist lists belong in `components/artists/`.
- Release cards, release grids, and release metadata displays belong in `components/releases/`.
- Team profiles and team grids belong in `components/team/`.
- Contact forms and contact detail blocks belong in `components/contact/`.

Components should be designed for reuse, but abstractions should only be introduced when they reduce real duplication or clarify the codebase.

## Supabase Integration

Supabase should provide the application database and backend services for structured content. Integration should be centralized in `lib/` so pages and components do not create ad hoc clients.

Recommended Supabase architecture:

- Store Supabase client creation helpers in `lib/supabase/`.
- Use server-side Supabase clients for Server Components, route handlers, and server actions.
- Use browser Supabase clients only inside Client Components that genuinely require browser-side Supabase access.
- Keep public read operations separated from authenticated or admin operations.
- Store generated database types in `types/` and use them for typed queries.
- Keep database schema, migrations, and seed data under `supabase/`.

Environment variables should follow framework conventions:

- Server-only secrets must not use the `NEXT_PUBLIC_` prefix.
- Browser-safe configuration may use `NEXT_PUBLIC_` only when it is intended to be exposed to the client.

Supabase Row Level Security policies should be planned before exposing write operations or authenticated workflows. Public website reads should be explicit, controlled, and aligned with the content model.

## Image Optimization

Images are central to the Grey Area Records experience and should be handled as a first-class architectural concern.

The application should use `next/image` for optimized images whenever possible. This supports automatic sizing, responsive loading, lazy loading, and format optimization according to Next.js capabilities.

Image usage should follow these principles:

- Use high-quality artist, release, and brand imagery.
- Provide meaningful `alt` text for informative images.
- Use empty `alt` text only for decorative images.
- Define stable image dimensions or responsive size constraints to prevent layout shift.
- Use the `sizes` attribute for responsive images.
- Configure allowed remote image sources in `next.config` when images are served from Supabase Storage or another external provider.
- Avoid using unoptimized background images for important content imagery.

If Supabase Storage is used for images, the storage strategy should define bucket names, access policies, image naming conventions, and cache behavior.

## SEO

The website should be built with strong technical SEO from the beginning.

SEO priorities include:

- Semantic HTML structure.
- Unique, descriptive page titles.
- Search-friendly artist and release URLs.
- Useful page descriptions.
- Open Graph and social sharing metadata.
- Accessible image descriptions where appropriate.
- Fast page loads and stable layout.
- A sitemap and robots configuration when the route structure is finalized.

Artist and release detail pages should be treated as important search entry points. Each detail page should have unique metadata and content that accurately represents the artist or release.

## Metadata

Metadata should use the Next.js Metadata API through exported `metadata` objects or `generateMetadata` functions.

Static routes can define metadata directly. Dynamic routes such as artist detail pages should use `generateMetadata` so the metadata can be derived from the artist content.

Metadata should include, where appropriate:

- Title
- Description
- Canonical URL
- Open Graph title and description
- Open Graph image
- Twitter card metadata
- Robots directives when needed

The root layout should define site-wide defaults. Individual routes should override those defaults when route-specific metadata is available.

## Performance

Performance is a core architectural requirement, not a final polishing step.

The application should prioritize:

- Server Components for content-heavy pages.
- Small Client Component boundaries.
- Optimized images.
- Minimal JavaScript sent to the browser.
- Static rendering where content allows.
- Clear caching and revalidation strategy for Supabase-backed content.
- Avoiding unnecessary animation or layout work.
- Stable dimensions for media-heavy components.
- Efficient font loading.

Framer Motion should be used with restraint. Motion should support the dark cinematic design direction, but it should not delay content, distract from artists, or create accessibility barriers.

## Accessibility

Accessibility should be treated as a baseline quality requirement.

The application should support:

- Semantic HTML.
- Keyboard navigation.
- Visible focus states.
- Sufficient color contrast.
- Meaningful link and button labels.
- Proper form labels and error messages.
- Descriptive alternative text for meaningful images.
- Reduced-motion considerations for animation.
- Logical heading structure.
- Responsive layouts that remain usable on mobile and desktop.

Interactive components should be built from accessible patterns. Where complex UI is introduced, keyboard behavior and screen reader behavior should be considered part of the component contract.

## Deployment on Vercel

The production application should be deployed on Vercel, using GitHub as the source of truth for code and deployment workflows.

Expected deployment model:

- GitHub repository connected to Vercel.
- Preview deployments generated for pull requests or branch updates.
- Production deployments generated from the approved production branch.
- Environment variables managed separately for local, preview, and production environments.
- Supabase project credentials configured through Vercel environment variables.
- Build and runtime behavior verified before production promotion.

The deployment architecture should keep secrets out of source control and ensure that environment-specific configuration is managed through Vercel and Supabase project settings.

## Architectural Principles

The architecture should follow these principles:

- Use Next.js App Router conventions rather than custom routing patterns.
- Prefer Server Components unless client-side behavior is required.
- Keep Client Components focused and intentional.
- Centralize Supabase integration and data access.
- Keep reusable UI separate from domain-specific components.
- Build mobile-first, accessible, and performant interfaces.
- Optimize images and metadata as core website features.
- Avoid adding future-scope features before approval.
- Keep implementation aligned with `docs/PROJECT.md` and `docs/DECISIONS.md`.
