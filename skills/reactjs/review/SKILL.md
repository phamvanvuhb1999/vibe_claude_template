---
name: reactjs/review
description: Review a React/TypeScript file for bugs, best practices, and performance issues
argument-hint: "[file path relative to project root]"
---

Review the file at $0 and check every category below. For each issue found: show the line number, explain why it's a problem, and provide the corrected code.

## Correctness
- [ ] Missing or wrong keys in `.map()` calls
- [ ] `useEffect` with stale closure (missing dependencies)
- [ ] Direct state mutation (e.g. `arr.push()`, `obj.key = value` without setter)
- [ ] `async` function passed directly as `useEffect` callback
- [ ] `useEffect` missing cleanup for subscriptions, timers, or event listeners

## TypeScript
- [ ] Use of `any` type without justification
- [ ] Missing return type on exported functions
- [ ] Props not typed with a TypeScript interface
- [ ] Type assertions (`as SomeType`) hiding real type mismatches

## Performance
- [ ] Expensive computation inside render not wrapped in `useMemo`
- [ ] Callback functions recreated every render without `useCallback` (when passed as props)
- [ ] Component receiving same props but not wrapped in `React.memo`
- [ ] Unnecessary state (derivable values stored in state)

## Code Quality
- [ ] Component doing too many things (> ~150 lines is a signal)
- [ ] Business logic inside a page or component (should be in a hook or service)
- [ ] Magic strings/numbers — use named constants
- [ ] API calls made directly in a component (should be in `ui/src/api/` + a hook)

## Security
- [ ] `dangerouslySetInnerHTML` used without sanitizing input
- [ ] User-controlled values used in `href` without validation

## Accessibility
- [ ] Interactive elements missing `aria-label` when text is not descriptive
- [ ] Images missing `alt` attribute
- [ ] Form inputs missing associated `<label>`

Summarize severity: **critical** (bug/security), **warning** (best practice), or **suggestion** (style/perf).
