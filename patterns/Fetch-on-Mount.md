---
name: "Fetch-on-Mount"
category: "data"
stack:
aliases:
---

# Fetch-on-Mount

## One-Line
Load data one time when a component first appears on screen.

## Analogy
Do this chore once when you walk in the door. Don't do it again unless you leave and come back.

## What It Looks Like
```tsx
useEffect(() => {
  fetchData()
}, [])  // empty array = run once on mount
```

## Where You'll See It
Any page or component that shows data from Supabase when it loads. Dashboard pages, list views, detail pages.

## Related Patterns
<!-- Add links as you encounter them -->
