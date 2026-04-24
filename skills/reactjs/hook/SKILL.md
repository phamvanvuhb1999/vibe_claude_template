---
name: reactjs/hook
description: Create a custom React hook with TypeScript and tests
argument-hint: "[hookName] [what it does]"
---

Create a custom React hook named use$0 in `ui/src/hooks/use$0.ts`.

## Rules

- Name must start with `use`
- Return a plain object `{}` — not an array — so callers pick what they need
- Add explicit TypeScript return type
- If it fetches data, always return `{ data, isLoading, error }`
- Clean up side effects in `useEffect` (return a cleanup function)
- Never fetch directly — import from `ui/src/api/`
- Add JSDoc comment describing the hook

## Structure

```ts
import { useState, useEffect } from 'react'

interface Use$0Return {
  // return shape
}

/**
 * use$0 — describe what it does
 */
const use$0 = (): Use$0Return => {
  const [isLoading, setIsLoading] = useState(false)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    // effect

    return () => {
      // cleanup
    }
  }, [])

  return {
    isLoading,
    error,
  }
}

export default use$0
```

## Test file: ui/src/hooks/use$0.test.ts

Use `@testing-library/react`'s `renderHook`:
- Test happy path (normal return values)
- Test loading state during async operations
- Test error state when API fails
- Mock API calls — do not make real HTTP requests in tests

Show a usage example after creating.
