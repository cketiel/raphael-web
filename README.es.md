<div align="center">

<img src=".github/logo.png" width="120" alt="Raphael">

# raphael-web

**Las webs de Raphael: el portal de reservas de las clínicas y la página pública de ETA.**

![Next.js 16](https://img.shields.io/badge/Next.js-16-000000)
![React 19](https://img.shields.io/badge/React-19-61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6)

[English](README.md) · **Español**

</div>

## Qué es

Raphael es una plataforma de transporte médico no urgente (NEMT). Este monorepo tiene la parte que se usa desde el navegador.

| Aplicación | Qué es | Estado |
|---|---|---|
| `apps/booking` | Portal donde las clínicas reservan y siguen los viajes de sus pacientes, y las empresas externas ven los que reciben | En uso |
| `apps/eta` | Página pública con la hora de llegada de un vehículo, exportada como ficheros estáticos | Prueba de concepto |
| `libs/api-client` | Tipos generados a partir de la descripción de la API | — |

## El portal de reservas

- Viajes uno a uno, regresos y will calls.
- Estado, posición del vehículo y hora de llegada, en vivo.
- Notificaciones, exportación a CSV, y usuarios y catálogo de cada clínica.
- Inglés y español, claro y oscuro.

El navegador nunca habla con la API: lo hace el servidor del portal, que guarda la sesión en una cookie cifrada.

## Ponerlo en marcha

Hacen falta [Node.js](https://nodejs.org) 22 o posterior y [pnpm](https://pnpm.io) 12.

```bash
pnpm install
cp apps/booking/.env.example apps/booking/.env.local
pnpm dev:booking
```

Rellena antes `.env.local`: explica cada valor. El portal se abre en `http://localhost:3000`.

## Comprobaciones

```bash
pnpm --filter booking typecheck
pnpm --filter booking lint
pnpm --filter booking test
pnpm --filter booking build
```

## Tipos de la API

```bash
pnpm --filter @raphael/api-client fetch-spec
pnpm api:types
```

La primera descarga la descripción de la API y la segunda escribe `libs/api-client/src/schema.d.ts`.
