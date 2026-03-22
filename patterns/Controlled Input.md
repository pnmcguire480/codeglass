---
name: "Controlled Input"
category: "component"
stack:
aliases:
---

# Controlled Input

## One-Line
Form fields where the displayed value comes from React state. Every keystroke updates state, and the field shows whatever state holds.

## Analogy
The input is a puppet — React state pulls the strings.

## What It Looks Like
```tsx
const [name, setName] = useState('')

<input
  value={name}                          // display comes FROM state
  onChange={e => setName(e.target.value)} // keystrokes UPDATE state
/>
```

## Where You'll See It
Every form in every project. This is the default way to handle form inputs in React.

## Related Patterns
<!-- Add links as you encounter them -->
