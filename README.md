# Pupusas Agent Platform 🫓

> Plataforma **Agent-as-a-Service** que toma las órdenes de las pupuserías de El Salvador
> mediante un agente conversacional, y las entrega en tiempo real al dashboard del dueño —
> eliminando los errores humanos de anotar y entregar mal los pedidos.

---

## 1. La idea en una frase

El cliente escanea un **QR en su mesa**, se abre un **chat con un agente de IA** que le muestra
el menú (pupusas, bebidas, extras) de esa pupusería, toma su orden conversando con él, y la
orden aparece **al instante** en el **dashboard del dueño**, asociada a la mesa correspondiente.

## 2. El problema que resolvemos

Las pupuserías viven de **volumen y rapidez**. En hora pico:

- El mesero anota mal la orden (tipo de pupusa, cantidad, sin queso, etc.).
- Se confunden las órdenes entre mesas.
- Se entrega lo que no se pidió → pérdida de producto, tiempo y reputación.
- Cuesta tener personal dedicado solo a tomar órdenes.

**Errores humanos = dinero perdido + clientes molestos.**

## 3. La solución y su propuesta de valor

| Para el **dueño** | Para el **cliente** |
| --- | --- |
| Cero errores de transcripción de órdenes | Ordena a su ritmo, sin esperar al mesero |
| Órdenes en tiempo real por mesa en un dashboard | Ve el menú completo con fotos y precios |
| Menos personal dedicado a tomar órdenes | Pregunta dudas al agente ("¿qué lleva la revuelta?") |
| Historial y métricas de venta | Sin instalar apps: solo escanea y conversa |
| Menú editable en segundos | Experiencia moderna y novedosa |

**Por qué el dueño paga:** le ahorra producto desperdiciado, acelera la rotación de mesas y
le da datos de venta que hoy no tiene. El valor es medible.

---

## 4. Modelo de negocio

- **SaaS multi-tenant** con **suscripción mensual por pupusería**.
- Planes escalonados (ej. *Básico* / *Pro*) diferenciados por: número de mesas, métricas
  avanzadas, multi-sucursal, etc.
- **MVP:** la plataforma **solo toma la orden**. El cliente paga en mesa/caja como siempre.
  Los pagos en línea (Wompi / N1co / tarjeta) se evalúan en una fase posterior.

---

## 5. Flujo de usuario (MVP)

```
┌──────────┐   escanea QR   ┌─────────────────┐   conversa   ┌──────────────┐
│ Cliente  │ ─────────────▶ │  Web Chat (PWA)  │ ───────────▶ │  Agente IA   │
│ (Mesa 15)│                │  /t/{tenant}/15  │              │  (Claude)    │
└──────────┘                └─────────────────┘              └──────┬───────┘
                                                                    │ crea orden
                                                                    ▼
                                                            ┌───────────────┐
                                                            │   API + DB    │
                                                            └───────┬───────┘
                                                                    │ realtime
                                                                    ▼
                                                            ┌───────────────┐
                                                            │  Dashboard    │
                                                            │  del Dueño    │  ← "Mesa 15: 3 revueltas, 1 frijol con queso, 2 horchatas"
                                                            └───────────────┘
```

1. Cada mesa tiene un **QR único** → `https://app/t/{pupuseriaId}/mesa/{mesaId}`.
2. El QR abre la **web-app de chat** (no requiere instalar nada).
3. El **agente** saluda, ofrece el menú de *esa* pupusería y responde dudas.
4. El cliente ordena conversando; el agente confirma la orden (cantidades, variantes, notas).
5. La orden se guarda y se **emite en tiempo real** al dashboard, **etiquetada por mesa**.
6. El dueño/cocina ve la orden, la marca como *en preparación* → *lista* → *entregada*.

---

## 6. Arquitectura del monorepo

**Stack:** TypeScript full-stack · **pnpm workspaces** + **Turborepo** · tipos compartidos
de punta a punta.

```
pupusas/
├── apps/
│   ├── web-chat/         # PWA de chat para el cliente (Next.js)  → la que abre el QR
│   ├── dashboard/        # Panel del dueño: órdenes en vivo, menú, métricas (Next.js)
│   └── api/              # Backend: API REST/tRPC (cualquiera de las dos) + lógica del agente + realtime (NestJS o Next API)
│
├── packages/
│   ├── agent/            # Núcleo del agente conversacional (Claude SDK, tools, prompts)
│   ├── db/               # Esquema + cliente (Prisma), migraciones, multi-tenant
│   ├── shared/           # Tipos, validaciones (zod), DTOs compartidos entre apps
│   ├── ui/               # Componentes React compartidos (design system)
│   └── config/           # Configs compartidas: tsconfig, eslint, tailwind
│
├── turbo.json
├── pnpm-workspace.yaml
└── package.json
```

### Componentes clave

| Componente | Responsabilidad | Tecnología propuesta |
| --- | --- | --- |
| **web-chat** | Interfaz de chat del cliente vía QR | Next.js (App Router), PWA, Tailwind |
| **dashboard** | Órdenes en vivo, gestión de menú/mesas, métricas | Next.js, Tailwind |
| **api** | Endpoints, orquestación del agente, eventos realtime | NestJS o Next.js API + tRPC |
| **agent** | Toma de orden conversacional, *tool calling* | **Claude API** (`@anthropic-ai/sdk`) |
| **db** | Persistencia multi-tenant | PostgreSQL + Prisma/Drizzle |
| **realtime** | Empuje de órdenes al dashboard | WebSockets / SSE (o Supabase Realtime / Pusher) |
| **auth** | Login del dueño, aislamiento por tenant | Auth.js / Clerk |

### El agente (núcleo del producto)

El agente vive en `packages/agent` y se construye sobre la **Claude API** con **tool use**:

- **Tools expuestas al agente:**
  - `get_menu(tenantId)` → devuelve el menú vigente de la pupusería.
  - `add_item_to_order(item, cantidad, variantes, notas)`.
  - `review_order()` → resume la orden para confirmación.
  - `submit_order(mesaId)` → persiste y dispara el evento realtime.
- **System prompt por tenant:** incorpora el nombre de la pupusería, su tono, su menú y reglas
  (ej. "no hay pupusas de arroz los lunes").
- **Prompt caching** para abaratar el contexto del menú repetido en cada conversación.

---

## 7. Modelo de datos (multi-tenant)

Aislamiento por `tenantId` (cada pupusería = un tenant). Esbozo inicial:

```
Tenant        (id, nombre, plan, estado_suscripcion, branding…)
User          (id, tenantId, email, rol)               // dueño / staff
Mesa          (id, tenantId, numero, qr_token)
MenuCategory  (id, tenantId, nombre, orden)             // Pupusas, Bebidas, Extras
MenuItem      (id, tenantId, categoryId, nombre, precio, descripcion, foto, disponible)
ItemVariant   (id, menuItemId, nombre, precio_extra)    // "sin queso", "loroco", etc.
Order         (id, tenantId, mesaId, estado, total, createdAt)
OrderItem     (id, orderId, menuItemId, cantidad, variantes, notas, subtotal)
Conversation  (id, tenantId, mesaId, mensajes…)         // trazabilidad de la charla
```

Estados de `Order`: `recibida → en_preparacion → lista → entregada` (+ `cancelada`).

---

## 8. Escalabilidad y consideraciones desde el día 1

- **Multi-tenant real:** todo dato lleva `tenantId`; aislamiento a nivel de consulta (y/o RLS
  en Postgres). Listo para miles de pupuserías sin reescribir.
- **Stateless API:** escala horizontal detrás de un balanceador.
- **Realtime desacoplado:** capa de eventos (SSE/WebSocket o servicio gestionado) que no
  bloquee la API.
- **Costos de IA controlados:** prompt caching + límites por conversación + modelo adecuado
  (ej. Haiku para flujos simples, Opus/Sonnet donde se necesite razonamiento).
- **Observabilidad:** logs de conversación y métricas de órdenes desde el inicio.
- **Offline-tolerante en cocina:** el dashboard debe tolerar reconexiones sin perder órdenes.
- **i18n:** español primero; estructura lista para otros mercados centroamericanos.

---

## 9. Roadmap por fases

### Fase 0 — Fundaciones
- [ ] Inicializar monorepo (pnpm + Turborepo), configs compartidas, CI básico.
- [ ] Esquema de base de datos multi-tenant + migraciones.
- [ ] Paquete `shared` con tipos y validaciones zod.

### Fase 1 — MVP del agente y la orden
- [ ] `packages/agent`: agente con tool use sobre menú estático de prueba.
- [ ] `web-chat`: UI de chat conectada al agente vía QR (un tenant *hardcoded*).
- [ ] Persistir órdenes en DB.
- [ ] `dashboard`: vista de órdenes en **tiempo real** por mesa + cambio de estado.

### Fase 2 — Multi-tenant y autogestión
- [ ] Auth del dueño + onboarding de pupusería.
- [ ] Editor de menú (categorías, ítems, variantes, fotos, disponibilidad).
- [ ] Generación de QR por mesa.
- [ ] Branding básico por tenant.

### Fase 3 — Monetización y pulido
- [ ] Planes y suscripción (cobro mensual).
- [ ] Métricas de venta para el dueño.
- [ ] Endurecimiento, pruebas con pupuserías piloto.

### Backlog / futuro
- Pagos en línea (Wompi / N1co / tarjeta).
- Canal **WhatsApp** además del web chat.
- Recomendaciones del agente / upselling ("¿una horchata para acompañar?").

---

## 10. Stack resumido

| Capa | Elección |
| --- | --- |
| Lenguaje | TypeScript (full-stack) |
| Monorepo | pnpm workspaces + Turborepo |
| Frontend | Next.js (App Router) + Tailwind + PWA |
| Backend | NestJS o Next.js API + tRPC |
| Agente IA | Claude API (`@anthropic-ai/sdk`) con tool use + prompt caching |
| Base de datos | PostgreSQL + Prisma o Drizzle |
| Realtime | WebSockets / SSE (o Supabase Realtime / Pusher) |
| Auth | Auth.js o Clerk |
| Deploy | Vercel (web) + contenedores para API/realtime |
