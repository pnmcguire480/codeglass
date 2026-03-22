---
name: "Conditional Render"
category: "component"
stack:
aliases:
---

# Conditional Render

## One-Line
Show different things on screen depending on what's in state. Three common shapes: ternary, short-circuit, and early return.

## Analogy
If/then/else, but for what shows up on screen.

## What It Looks Like
```tsx
// Ternary — show one of two things
{isLoading ? <Spinner /> : <DataList />}

// Short-circuit — show or hide
{error && <ErrorMessage text={error} />}

// Early return — bail out of the whole component
if (!user) return <LoginPrompt />
```

## Where You'll See It
Everywhere. Loading spinners, error messages, auth checks, empty states, feature flags.

## Related Patterns
<!-- Add links as you encounter them -->
