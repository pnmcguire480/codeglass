---
name: "Loading-Error-Data Triad"
category: "state"
stack:
aliases:
---

# Loading-Error-Data Triad

## One-Line
Three pieces of state that almost always exist together in any component that fetches data. They drive what the component shows: loading spinner, error message, or actual content.

## Analogy
Three roommates that always move in together.

## What It Looks Like
```tsx
const [data, setData] = useState(null)
const [loading, setLoading] = useState(true)
const [error, setError] = useState(null)

// In the render:
if (loading) return <Spinner />
if (error) return <ErrorMessage text={error} />
return <DataDisplay data={data} />
```

## Where You'll See It
Every component that fetches data from Supabase or any API. This pattern + Fetch-on-Mount is the most common combo you'll see.

## Related Patterns
<!-- Add links as you encounter them -->
