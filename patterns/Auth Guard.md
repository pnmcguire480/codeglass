---
name: "Auth Guard"
category: "supabase"
stack:
aliases:
---

# Auth Guard

## One-Line
Verify the user has an active session before showing protected content. Usually done as a wrapper component around protected routes.

## Analogy
Check ID at the door before letting anyone into the party.

## What It Looks Like
```tsx
function ProtectedRoute({ children }) {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    supabase.auth.getUser().then(({ data: { user } }) => {
      setUser(user)
      setLoading(false)
    })
  }, [])

  if (loading) return <Spinner />
  if (!user) return <Navigate to='/login' />
  return children
}
```

## Where You'll See It
Any app with login. Wraps protected routes so unauthenticated users get redirected.

## Related Patterns
<!-- Add links as you encounter them -->
