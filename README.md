# 14 — Testing con TypeScript

## Objetivo

Escribir tests tipados en backend (Jest + ts-jest) y frontend (Vitest), con mocks que respetan las interfaces de TypeScript.

## Tareas

### Tarea 1 — Tests de servicio con mocks tipados (`tests/backend/articleService.test.ts`)
```ts
// jest.Mocked<T> crea un tipo donde todos los métodos son jest.Mock
const mockRepo: jest.Mocked<IArticleRepository> = {
  findAll: jest.fn(),
  findById: jest.fn(),
  create: jest.fn(),
  update: jest.fn(),
  remove: jest.fn(),
}

// Si cambias la interfaz IArticleRepository,
// el mock da error de compilación si no lo actualizas
const service = new ArticleService(mockRepo)
```

### Tarea 2 — Tests de integración HTTP (`tests/backend/articles.http.test.ts`)
```ts
import request from 'supertest'
import app from '../../src/app'

describe('POST /articles', () => {
  test('201 con datos válidos', async () => {
    const body: CreateArticleInput = {
      title: 'Test Article',
      content: 'Content that is long enough to pass validation.',
      author: 'Test Author',
      published: false,
      tags: [],
    }
    const res = await request(app).post('/articles').send(body)
    // res.body está sin tipar — el punto es que los tests compilan
    expect(res.status).toBe(201)
  })
})
```

### Tarea 3 — Tests de componentes React con Vitest (`tests/frontend/`)
```tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { ArticleCard } from '../../src/components/ArticleCard'

test('llama onRead con el id correcto', () => {
  const onRead = vi.fn()
  render(
    <ArticleCard
      id={1}
      title="Test"
      author="Ana"
      publishedAt={new Date()}
      onRead={onRead}
    />
  )
  fireEvent.click(screen.getByText('Leer'))
  expect(onRead).toHaveBeenCalledWith(1)
})
```

### Tarea 4 — Tests del hook useApi
```ts
// Vitest puede mockear módulos
vi.mock('../../src/api/articles', () => ({
  articlesApi: {
    getAll: vi.fn().mockResolvedValue({ data: mockArticles }),
  },
}))
```

## Estructura esperada

```
14-ts-testing/
├── src/
│   ├── backend/    ← copia del ejercicio 06
│   └── frontend/   ← copia del ejercicio 11
├── tests/
│   ├── backend/
│   │   ├── articleService.test.ts
│   │   └── articles.http.test.ts
│   └── frontend/
│       ├── ArticleCard.test.tsx
│       └── useApi.test.ts
└── package.json
```

## Criterios de evaluación

- [ ] Los mocks de repositorio implementan `jest.Mocked<IArticleRepository>` — no son `any`
- [ ] Si la interfaz cambia, los mocks dan error de compilación (no solo en runtime)
- [ ] Los tests de componentes comprueban comportamiento, no implementación
- [ ] `vi.fn()` tiene el tipo correcto según el mock
