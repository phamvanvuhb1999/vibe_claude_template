---
name: reactjs/component
description: Generate a React component with TypeScript, props interface, and tests
argument-hint: "[ComponentName] [optional: brief description]"
---

Create a React component named $0 inside `ui/src/components/$0/`.

## Files to create

### ui/src/components/$0/$0.tsx
Rules:
- Define a `$0Props` TypeScript interface above the component
- Destructure props in the function signature
- Use Tailwind CSS for all styling — no inline styles
- Handle these states when relevant: `isLoading`, `error`, `isEmpty`
- Add a JSDoc comment describing what the component does
- Default export at the bottom

```tsx
interface $0Props {
  // props here
}

/**
 * $0 — describe what it does
 */
const $0 = ({ ...props }: $0Props) => {
  return (
    <div>
      {/* content */}
    </div>
  )
}

export default $0
```

### ui/src/components/$0/$0.test.tsx
- Import from `@testing-library/react`
- Test: renders without crashing
- Test: main visible content or interaction
- Test: edge cases (empty, loading, error) if applicable
- Prefer `screen.getByRole` and `screen.getByText` over `getByTestId`

### ui/src/components/$0/index.ts
```ts
export { default } from './$0'
```

After creating, show a usage example.
