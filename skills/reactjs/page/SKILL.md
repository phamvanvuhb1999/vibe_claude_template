---
name: reactjs/page
description: Create a route-level React page component
argument-hint: "[PageName] [route path e.g. /profile/:id]"
---

Create a page component named $0Page in `ui/src/pages/$0Page.tsx`.

## Rules

- Pages are route-level — they compose smaller components, not build UI themselves
- Fetch data via custom hooks from `ui/src/hooks/` (create the hook if needed)
- Always handle loading and error states explicitly
- Use React Router hooks where needed: `useParams`, `useNavigate`, `useSearchParams`
- Keep pages thin — no business logic directly in the page
- Export as default

## Structure

```tsx
import { useParams, useNavigate } from 'react-router-dom'

/**
 * $0Page — describe what this route renders
 */
const $0Page = () => {
  const { id } = useParams()
  const navigate = useNavigate()

  const { data, isLoading, error } = use$0(id)

  if (isLoading) return <div className="flex justify-center p-8">Loading...</div>
  if (error) return <div className="text-red-500 p-8">{error}</div>

  return (
    <main className="container mx-auto px-4">
      {/* compose components here */}
    </main>
  )
}

export default $0Page
```

## Also update ui/src/App.tsx

Add the new route inside the router:
```tsx
<Route path="[route path]" element={<$0Page />} />
```

Show the full route path and how to navigate to this page programmatically.
