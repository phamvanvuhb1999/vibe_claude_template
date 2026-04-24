---
name: reactjs/api
description: Create typed Axios API functions for a resource
argument-hint: "[resource] [operations: get|create|update|delete|all]"
---

Create API functions for the "$0" resource in `ui/src/api/$0.ts`.

## First: ensure ui/src/api/client.ts exists

If it doesn't exist, create it:
```ts
import axios from 'axios'

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL ?? 'http://localhost:8000',
  headers: { 'Content-Type': 'application/json' },
})

// Attach JWT token to every request
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('token')
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

// Global error handling
apiClient.interceptors.response.use(
  (res) => res,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('token')
      window.location.href = '/login'
    }
    return Promise.reject(error)
  }
)

export default apiClient
```

## ui/src/api/$0.ts

Rules:
- Import `apiClient` from `./client`
- Define TypeScript interfaces for the resource shape
- Separate interfaces for Create/Update payloads (omit `id` and server-set fields)
- All functions are `async` and return typed `Promise<T>`
- Let errors bubble up — do not catch inside API functions

```ts
import apiClient from './client'

export interface $0 {
  id: string
  // add fields matching the FastAPI response schema
}

export interface Create$0Payload {
  // fields for POST body (no id)
}

export interface Update$0Payload {
  // fields for PATCH body (all optional)
}

export const get$0s = async (): Promise<$0[]> => {
  const { data } = await apiClient.get<$0[]>('/$0s')
  return data
}

export const get$0ById = async (id: string): Promise<$0> => {
  const { data } = await apiClient.get<$0>(`/$0s/${id}`)
  return data
}

export const create$0 = async (payload: Create$0Payload): Promise<$0> => {
  const { data } = await apiClient.post<$0>('/$0s', payload)
  return data
}

export const update$0 = async (id: string, payload: Update$0Payload): Promise<$0> => {
  const { data } = await apiClient.patch<$0>(`/$0s/${id}`, payload)
  return data
}

export const delete$0 = async (id: string): Promise<void> => {
  await apiClient.delete(`/$0s/${id}`)
}
```

Only generate the operations requested in the arguments.
