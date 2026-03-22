---
name: "Callback Prop"
category: "data"
stack:
aliases:
---

# Callback Prop

## One-Line
A parent passes a function to a child component. The child calls it when something happens, without knowing what the function does.

## Analogy
The child rings a bell. The parent decides what to do when they hear it.

## What It Looks Like
```tsx
// Parent passes the function
<InspectionForm onSuccess={() => refetchList()} />

// Child calls it when done
const handleSubmit = async () => {
  await saveToDatabase()
  props.onSuccess()  // ring the bell
}
```

## Where You'll See It
Forms that need to tell a parent to refresh data. Modals that close after saving. Any child that triggers a parent action.

## Related Patterns
<!-- Add links as you encounter them -->
