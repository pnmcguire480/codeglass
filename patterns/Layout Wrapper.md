---
name: "Layout Wrapper"
category: "component"
stack:
aliases:
---

# Layout Wrapper

## One-Line
A component that provides shared structure (navigation, sidebar, footer) and renders different page content inside it.

## Analogy
The picture frame stays the same — only the painting inside changes.

## What It Looks Like
```tsx
function DashboardLayout() {
  return (
    <div className='flex'>
      <Sidebar />        {/* always visible */}
      <main className='flex-1'>
        <Outlet />       {/* this is where child pages render */}
      </main>
    </div>
  )
}
```

## Where You'll See It
Dashboard shells, app layouts, marketing page wrappers. Any shared structure around changing content.

## Related Patterns
<!-- Add links as you encounter them -->
