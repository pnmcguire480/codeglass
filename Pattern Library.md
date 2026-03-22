# Pattern Library

Named patterns from the React / TypeScript / Supabase / Tailwind / Vite stack.
Each pattern is its own note. When Claude mentions a pattern in a walkthrough,
it links here automatically.

Learn these by name. Once you recognize a pattern, you'll see it everywhere.

---

## Data Patterns
- [[Fetch-on-Mount]] — Load data once when a component appears
- [[Fetch-on-Change]] — Reload data when a value changes
- [[Optimistic Update]] — Update UI first, sync to database after
- [[Callback Prop]] — Child signals parent via a passed function
- [[Data Journey]] — Tracing technique, not a code pattern

## Component Patterns
- [[Controlled Input]] — Form field backed by React state
- [[Conditional Render]] — Show different things based on state
- [[List Render]] — Turn an array into components with `.map()`
- [[Container-Presenter]] — Separate data logic from display
- [[Layout Wrapper]] — Shared structure around child pages

## State Patterns
- [[Local State]] — State that belongs to one component
- [[Lifted State]] — State moved to a shared parent
- [[Loading-Error-Data Triad]] — Three states that always travel together

## Supabase Patterns
- [[Single Client]] — One Supabase client for the whole app
- [[RLS-Aware Insert]] — Check both data AND error after insert
- [[Type-Generated Schema]] — TypeScript types from database schema
- [[Auth Guard]] — Check session before showing protected content
- [[Realtime Subscription]] — Live updates from database changes

## TypeScript Patterns
- [[Interface for Props]] — Define what a component needs
- [[Type Narrowing]] — Check what type something is before using it
- [[Generic Types]] — Reusable type templates

## Routing Patterns
- [[Route-to-Component]] — URLs map to React components
- [[Protected Route Wrapper]] — Auth check before rendering
- [[Nested Routes]] — Parent layouts with child pages

## Styling Patterns
- [[Utility-First Tailwind]] — Style with class names directly
- [[Conditional Classes]] — Toggle styles based on state
- [[Responsive Prefixes]] — Breakpoint-based styling
