---
name: "Optimistic Update"
category: "data"
stack:
aliases:
---

# Optimistic Update

## One-Line
Update the UI immediately before the database confirms. Roll back if it fails.

## Analogy
Move the piece on the chessboard now, then check if the server agrees. If it doesn't, put the piece back.

## What It Looks Like
```tsx
// 1. Update UI immediately
setTodos(prev => prev.map(t => t.id === id ? { ...t, done: true } : t))
// 2. Then tell the database
const { error } = await supabase.from('todos').update({ done: true }).eq('id', id)
// 3. If it failed, undo
if (error) setTodos(prev => prev.map(t => t.id === id ? { ...t, done: false } : t))
```

## Where You'll See It
Toggle switches, like buttons, drag-and-drop reordering. Anywhere the UI needs to feel instant.

## Related Patterns
<!-- Add links as you encounter them -->
