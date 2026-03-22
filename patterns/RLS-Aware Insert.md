---
name: "RLS-Aware Insert"
category: "supabase"
stack:
aliases:
---

# RLS-Aware Insert

## One-Line
When Row Level Security (RLS) blocks an insert, Supabase returns success with null data instead of an error. You must check BOTH error and data.

## Analogy
The bouncer can reject you without saying a word. Check if you actually got in.

## What It Looks Like
```tsx
const { data, error } = await supabase
  .from('inspections')
  .insert(formData)
  .select()          // .select() returns the inserted row

if (error) {
  showError(error.message)    // explicit database error
  return
}
if (!data || data.length === 0) {
  showError('Insert blocked — check RLS policies')  // silent RLS rejection
  return
}
```

## Where You'll See It
Every Supabase insert and update in any project with RLS enabled (which should be all of them).

## Related Patterns
<!-- Add links as you encounter them -->
