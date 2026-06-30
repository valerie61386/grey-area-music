# Coding Standards

## Purpose

This document defines how every AI assistant, developer, and contributor should behave when working in the Grey Area Records repository. It is an engineering handbook for maintaining a consistent, production-quality Next.js application without drifting away from approved product, design, and architecture decisions.

## Table of Contents

- Overview
- Contributor Conduct
- Locked Project Direction
- Architecture Changes
- Component Standards
- Server and Client Components
- TypeScript Standards
- Tailwind Standards
- Accessibility Standards
- Naming Conventions
- Reuse and Composition
- Performance Standards
- Documentation Standards
- Production Quality Checklist

## Overview

Grey Area Records is a professional software project. All contributions should protect the approved design language, technology stack, site structure, and long-term maintainability of the application.

Contributors should write code that is clear, typed, accessible, reusable where appropriate, and aligned with the architecture documented in `docs/ARCHITECTURE.md` and the locked decisions documented in `docs/DECISIONS.md`.

## Contributor Conduct

Every contributor should work with discipline and restraint.

Required behavior:

- Build production-quality code.
- Prefer TypeScript for all application code.
- Keep components small and focused.
- Prefer reusable components.
- Prefer composition over duplication.
- Prioritize accessibility from the beginning.
- Maintain consistent naming conventions.
- Preserve the existing design language.
- Document significant decisions.
- Avoid premature optimization.
- Never create unnecessary abstractions.

Contributors should make the smallest responsible change that satisfies the requirement while keeping the system easier to understand and maintain.

## Locked Project Direction

The approved project direction is not open for casual reinterpretation.

Contributors must not:

- Suggest changing frameworks.
- Replace Next.js with another framework.
- Replace React with another UI library.
- Replace TypeScript with untyped JavaScript.
- Redesign approved pages.
- Introduce a new design language.
- Add unapproved routes, products, or major features.
- Rework architecture because of personal preference.

The approved stack and design direction are recorded in `docs/DECISIONS.md`. If a request conflicts with those decisions, the conflict should be raised before implementation.

## Architecture Changes

Major architectural changes must be explained before they are implemented.

Examples of major architectural changes include:

- Changing routing structure.
- Changing data-fetching strategy.
- Adding a new state management library.
- Introducing a new UI system.
- Changing Supabase integration patterns.
- Adding new build, deployment, or hosting assumptions.
- Moving large groups of files or changing ownership boundaries.

Before making a major architectural change, contributors should document:

- What problem the change solves.
- Why the current architecture is insufficient.
- What alternatives were considered.
- What files, routes, or workflows will be affected.
- How the change supports the approved project goals.

Significant approved decisions should be recorded in `docs/DECISIONS.md` or the most relevant supporting document.

## Component Standards

Components should be small, readable, and purposeful.

Component expectations:

- Keep components focused on one responsibility.
- Use clear props and typed interfaces.
- Prefer composition over deeply nested conditional logic.
- Keep presentation components separate from data access when practical.
- Avoid large, multipurpose components that are difficult to test or reuse.
- Use domain folders for domain-specific components.
- Use `components/ui/` for reusable primitives.
- Use `components/layout/` for site-level layout components.

Reusable components should be introduced when they remove real duplication, clarify intent, or support a repeated design pattern. Contributors should not create abstractions merely because a pattern might be reused later.

## Server and Client Components

Next.js App Router uses Server Components by default. Contributors should preserve that model.

Use Server Components by default for:

- Pages.
- Layouts.
- Static sections.
- Data fetching for public content.
- Rendering content from Supabase.
- Components that do not need browser APIs or React client hooks.

Use Client Components only when necessary for:

- State.
- Effects.
- Refs.
- Event handlers.
- Browser APIs.
- Interactive menus.
- Forms with client-side behavior.
- Framer Motion animations that require browser execution.

Client boundaries should be as small as practical. Do not mark an entire page as a Client Component when only one child component requires client-side behavior.

## TypeScript Standards

TypeScript should be used consistently across the application.

TypeScript expectations:

- Define explicit types for component props.
- Use generated Supabase types where available.
- Avoid `any` unless there is a documented reason.
- Prefer narrow types over broad catch-all types.
- Keep shared types in `types/` when they are used across multiple areas.
- Keep route-specific or component-specific types close to their usage.
- Do not duplicate type definitions when a shared type already exists.

Types should clarify intent and protect future contributors from accidental misuse.

## Tailwind Standards

Tailwind should be used as the primary styling approach.

Tailwind expectations:

- Prefer utility classes over custom CSS for standard layout, spacing, typography, and color.
- Keep class lists readable and organized.
- Extract repeated visual patterns into reusable components when appropriate.
- Use project design tokens and configured theme values when available.
- Avoid arbitrary values unless they are necessary for an approved design detail.
- Preserve the approved dark cinematic, minimal design language.
- Maintain responsive, mobile-first styling.
- Avoid one-off styling that cannot scale across the site.

Custom CSS should be limited to global foundations, design tokens, complex effects, or cases where Tailwind utilities are not the right tool.

## Accessibility Standards

Accessibility is a core quality requirement.

Contributors must prioritize:

- Semantic HTML.
- Logical heading order.
- Keyboard navigation.
- Visible focus states.
- Sufficient color contrast.
- Proper form labels.
- Clear validation and error messaging.
- Descriptive link and button labels.
- Meaningful image `alt` text.
- Empty `alt` text for decorative images.
- Reduced-motion considerations for animated experiences.

Interactive components must be usable without a mouse. Visual polish is not complete unless the experience is also accessible.

## Naming Conventions

Naming should be consistent, descriptive, and predictable.

General naming standards:

- Use PascalCase for React components.
- Use camelCase for variables, functions, and hooks.
- Prefix React hooks with `use`.
- Use kebab-case for route segments.
- Use descriptive file and folder names.
- Name components after their role in the interface.
- Avoid vague names such as `Thing`, `Stuff`, `Wrapper`, or `NewComponent`.

Names should help a future contributor understand what the code does without needing to inspect every implementation detail.

## Reuse and Composition

The codebase should favor reusable, composable building blocks.

Contributors should:

- Reuse existing components before creating new ones.
- Compose smaller components into larger sections.
- Keep shared primitives generic enough to be useful.
- Keep domain components specific enough to remain understandable.
- Avoid copy-pasting component logic across pages.
- Avoid abstractions that hide important behavior or make simple code harder to follow.

Composition should make the interface easier to build and maintain. It should not create unnecessary indirection.

## Performance Standards

Performance should be considered throughout implementation, but contributors should avoid premature optimization.

Performance expectations:

- Use Server Components by default.
- Keep Client Components small.
- Optimize images with Next.js image patterns.
- Avoid sending unnecessary JavaScript to the browser.
- Avoid large dependencies unless they are justified.
- Use Framer Motion carefully and intentionally.
- Prevent layout shift with stable media dimensions.
- Keep pages responsive and fast on mobile devices.

Optimization work should be driven by actual needs, clear risk, or measurable performance concerns.

## Documentation Standards

Significant decisions should be documented.

Documentation is required when:

- A decision affects architecture.
- A decision affects design direction.
- A decision changes routing or data structure.
- A tradeoff is made that future contributors need to understand.
- A new pattern is introduced for repeated use.

Documentation should be concise, accurate, and placed in the most relevant file under `docs/`.

## Production Quality Checklist

Before work is considered complete, contributors should confirm:

- The implementation follows the approved framework and stack.
- Approved design language is preserved.
- Components are small and composable.
- TypeScript is used appropriately.
- Server Components are used by default.
- Client Components are used only when necessary.
- Accessibility has been considered and tested where relevant.
- Tailwind classes follow project conventions.
- Naming is consistent and descriptive.
- No unnecessary abstractions were introduced.
- No approved page was redesigned without permission.
- Significant decisions were documented.
- The result is suitable for a production-quality website.
