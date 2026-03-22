---
name: "Single Client"
category: "supabase"
stack:
aliases:
---

# Single Client

## One-Line
Create the Supabase client once in a shared file. Import it everywhere. Never call createClient() inside a component.

## Analogy
One phone line for the whole office. Everyone uses the same one so calls don't get crossed.

## What It Looks Like
```tsx
// lib/supabase.ts — the ONE client
import { createClient } from '@supabase/supabase-js'
export const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
)

// In any component — import, don't create
import { supabase } from '@/lib/supabase'
```

## Where You'll See It
Every single file that talks to Supabase. If you see createClient inside a component, that's a bug.

## Related Patterns
<!-- Add links as you encounter them -->
