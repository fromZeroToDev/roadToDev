# Plan de Estudio: Desarrollador Full-Stack (Nivel Junior)

**Duración estimada:** 26 semanas (~6 meses) con 1.5–2 horas diarias
**Metodología:** 70% práctica / 30% teoría. Todo tu código en GitHub desde el día 1 (mínimo un commit diario).
**Regla de oro:** si te atascas más de 45 minutos en un mismo error, busca en Google/documentación o pregunta; no pierdas horas mirando la misma línea.

## Cómo usar este plan
- Marca las casillas `[x]` al completar cada tarea o proyecto
- Cada fase termina con una entrega del **proyecto norte** que debe quedar desplegada y con README
- No avances de fase sin terminar su entrega del proyecto norte

---

# Proyecto norte: Portal de Servicios Empresariales

Durante todo el path construiremos **un solo producto con lógica de negocio real**, como en un empleo: un portal donde empresas se registran y solicitan trámites, con un panel administrativo para funcionarios.

### Actores y roles
- **Visitante:** ve la landing institucional y el catálogo de servicios
- **Empresa (usuario registrado):** crea cuenta, registra su empresa, solicita trámites, consulta el estado de sus solicitudes
- **Funcionario/admin:** gestiona las solicitudes entrantes, administra empresas y ve métricas

### Entidades principales
`usuarios` · `empresas` · `tipos_de_tramite` · `solicitudes` (con estados y documentos)

### Flujo de una solicitud (reglas de negocio)
`Recibida → En revisión → Aprobada / Rechazada`
(Ejemplo de regla: no se puede aprobar una solicitud que no pasó por revisión; una renovación solo aplica si la matrícula está activa o vencida.)

### Evolución por fase

| Fase | Entrega del portal |
|---|---|
| 1 | **v0 estática:** landing + catálogo de servicios + formularios (HTML/CSS) |
| 2 | **v1 interactiva:** validaciones reales y flujo simulado con localStorage (JS) |
| 3 | **v2 SPA:** login simulado, Mis Trámites, panel admin mockeado (React) |
| 4 | **v3 backend:** API REST con auth por roles y PostgreSQL |
| 5 | **v4 final:** full-stack completo, desplegado y con tests |

Los mini proyectos son tu gimnasio técnico; el portal es el producto que crece.

---

## Fase 0 — Preparación del entorno (Semana 1)

**Temas:** herramientas, terminal básica, Git/GitHub

### Tareas
- [x] Instalar VS Code (extensiones: Prettier, ESLint, Live Server)
- [x] Instalar Node.js (versión LTS) y verificar con `node -v`
- [x] Crear cuenta en GitHub y configurar Git (`user.name`, `user.email`)
- [x] Terminal: `cd`, `ls`, `mkdir`, `rm`
- [x] Git: `init`, `add`, `commit`, `push`, `clone`

### Mini proyecto
- [x] **Repo `roadToDev`**: creado en GitHub, aquí vive este plan y todo tu avance (primer push hecho)

---

## Fase 1 — Fundamentos Web: HTML y CSS (Semanas 2–5)

**Temas:** HTML semántico, selectores, box model, flexbox, grid, responsive, formularios

### Tareas
- [ ] HTML: etiquetas semánticas, listas, tablas, imágenes, enlaces, formularios
- [ ] CSS: selectores, especificidad, box model, unidades (px, %, rem, em)
- [ ] Completar Flexbox Froggy
- [ ] Completar CSS Grid Garden
- [ ] Diseño mobile-first y media queries
- [ ] Variables CSS y transiciones básicas

### Mini proyectos
- [ ] **CV personal** en HTML/CSS (una página)
- [ ] **Clon de una landing page real** (ej. Spotify, Netflix) solo con HTML/CSS
- [ ] **Formulario de registro** con estilos de error y éxito

### Proyecto integrador 1 — Portal v0 (estático)
- [ ] **Portal de Servicios Empresariales (HTML/CSS puro)**: landing institucional, catálogo de servicios con cards (registro de matrícula, renovación, certificados), formularios de registro de empresa y solicitud de trámite, responsive con menú hamburguesa, desplegado en GitHub Pages

---

## Fase 2 — JavaScript (Semanas 6–10)

**Temas:** fundamentos, DOM, eventos, ES6+, asincronía, APIs, localStorage

### Tareas
- [ ] Tipos, operadores, condicionales, bucles
- [ ] Funciones, arrow functions, scope
- [ ] Arrays: `map`, `filter`, `reduce`, `find`, `sort`
- [ ] Objetos, destructuring, spread/rest
- [ ] DOM: seleccionar, crear y modificar elementos; eventos
- [ ] Template literals, módulos (import/export)
- [ ] Promesas, `async/await`, `try/catch`
- [ ] `fetch()` y manejo de errores de red
- [ ] localStorage

### Mini proyectos
- [ ] **Calculadora**
- [ ] **Lista de tareas** con localStorage (agregar, completar, borrar, filtrar)
- [ ] **Buscador de Pokémon** con PokeAPI (fetch + render dinámico)
- [ ] **Piedra, papel o tijera** contra la máquina
- [ ] **Gestor de gastos personales**: ingresos/gastos, totales con `reduce`, filtros por mes

### Proyecto integrador 2 — Portal v1 (interactivo)
- [ ] **Portal con JavaScript vanilla**: validación real del formulario de registro de empresa, flujo simulado completo de solicitud de trámite persistido en localStorage, sección "Mis Trámites" mostrando estados (`Recibida/En revisión/Aprobada`), buscador y filtros en el catálogo de servicios

---

## Fase 3 — React (Semanas 11–15)

**Temas:** componentes, hooks, estado, rutas, consumo de APIs

### Tareas
- [ ] Crear proyecto con Vite y entender su estructura
- [ ] Componentes funcionales y props
- [ ] `useState` y formularios controlados
- [ ] Listas, keys y renderizado condicional
- [ ] `useEffect` y ciclo de vida
- [ ] React Router: rutas, params, navegación
- [ ] Custom hooks básicos
- [ ] Context API para estado global simple

### Mini proyectos
- [ ] **Todo app en React** (migrar la de JavaScript vanilla)
- [ ] **Buscador de películas** con TMDB API: búsqueda + paginación + detalle
- [ ] **Quiz interactivo**: preguntas, puntaje y temporizador
- [ ] **Mini Netflix**: carruseles por categoría, favoritos con Context + localStorage

### Proyecto integrador 3 — Portal v2 (SPA React)
- [ ] **Portal en React**: rutas públicas y privadas (React Router), login/logout simulado con Context, dashboard "Mis Trámites" por empresa, panel admin con lista de solicitudes mockeadas y botones de cambio de estado, datos servidos desde un JSON local (simula tu futura API), desplegado en Vercel

---

## Fase 4 — Backend: Node.js, Express y SQL (Semanas 16–20)

**Temas:** servidor HTTP, API REST, middleware, PostgreSQL, autenticación

### Tareas
- [ ] Node: módulos, npm, scripts, variables de entorno (`.env`)
- [ ] Express: rutas, params, query strings, respuestas JSON
- [ ] API REST: GET/POST/PUT/DELETE con códigos de estado correctos
- [ ] Middleware: logger propio, validaciones, manejo de errores centralizado
- [ ] SQL: CREATE TABLE, INSERT, SELECT, UPDATE, DELETE, JOIN
- [ ] Conectar Express con PostgreSQL (pg o Prisma)
- [ ] Autenticación: bcrypt (hash de contraseñas) + JWT
- [ ] Probar endpoints con Postman o Thunder Client
- [ ] Configurar CORS

### Mini proyectos
- [ ] **API CRUD de notas** (en memoria, sin DB)
- [ ] **API con registro/login** (JWT + contraseñas hasheadas)
- [ ] **API REST de biblioteca** (libros + autores + préstamos, con roles)
- [ ] **Práctica SQL**: escribir 10 consultas con JOIN sobre un dataset de ejemplo

### Proyecto integrador 4 — API del Portal
- [ ] **API REST del Portal de Servicios Empresariales**: auth JWT con roles (empresa/admin), CRUD de empresas y trámites, PostgreSQL con tablas relacionadas (`usuarios`, `empresas`, `tipos_de_tramite`, `solicitudes`), transición de estados con reglas de negocio, validaciones y endpoints documentados en el README

---

## Fase 5 — Full-Stack: integración y despliegue (Semanas 21–26)

**Temas:** conectar frontend y backend, testing, despliegue

### Tareas
- [ ] Consumir tu propia API desde React (fetch/axios)
- [ ] Login real con JWT y rutas protegidas en el frontend
- [ ] Estados de carga y error en la UI (spinners, mensajes)
- [ ] Testing básico con Vitest o Jest (funciones y un componente)
- [ ] Deploy: backend en Render/Railway, frontend en Vercel/Netlify
- [ ] README profesional: descripción, stack, instalación, capturas

### Proyecto final — Portal v4 (full-stack completo)
- [ ] **Portal de Servicios Empresariales desplegado**: React + Express + PostgreSQL conectados de punta a punta

Requisitos mínimos del proyecto final:
- [ ] Registro/login con JWT y roles (empresa y funcionario/admin)
- [ ] Flujo completo de trámite: solicitud → revisión → aprobación/rechazo, con reglas de negocio
- [ ] CRUD completo de al menos 2 entidades relacionadas
- [ ] Panel admin con métricas básicas (solicitudes por estado, por servicio)
- [ ] React con rutas protegidas y manejo de estados de carga/error
- [ ] Base de datos PostgreSQL
- [ ] Tests básicos de una parte crítica (ej. transición de estados)
- [ ] Desplegado y accesible públicamente
- [ ] README con capturas, stack y explicación técnica

---

## Fase 6 — Preparación para buscar empleo (continua desde la semana 24)

- [ ] Crear tu portfolio personal (con React) presentando el Portal como proyecto estrella
- [ ] LinkedIn actualizado + CV de una página
- [ ] Buen README en cada proyecto del portafolio
- [ ] 2–3 ejercicios lógicos por semana (Codewars / LeetCode nivel fácil)
- [ ] Ensayar explicar tus proyectos en voz alta
- [ ] Aplicar a vacantes junior/trainee y participar en comunidades tech

---

## Recursos gratuitos recomendados

| Tema | Recurso |
|---|---|
| HTML/CSS/JS | freeCodeCamp, MDN Web Docs |
| CSS práctico | Flexbox Froggy, CSS Grid Garden |
| JavaScript | javascript.info |
| React | react.dev (documentación oficial) |
| Node/Express | expressjs.com |
| SQL | sqlbolt.com |
| Git | learngitbranching.js.org |

## Ritmo semanal sugerido
- **Lunes a viernes:** 1h teoría + 1h práctica
- **Sábado:** avanzar el proyecto de la fase
- **Domingo:** repaso + commit + anotar lo aprendido (refuerza el conocimiento)
