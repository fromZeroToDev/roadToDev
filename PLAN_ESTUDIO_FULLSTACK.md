# Plan de Estudio: Desarrollador Full-Stack (Nivel Junior)

**Duración estimada:** 26 semanas (~6 meses) con 1.5–2 horas diarias
**Metodología:** 70% práctica / 30% teoría. Todo tu código en GitHub desde el día 1 (mínimo un commit diario).
**Regla de oro:** si te atascas más de 45 minutos en un mismo error, busca en Google/documentación o pregunta; no pierdas horas mirando la misma línea.

## Cómo usar este plan
- Marca las casillas `[x]` al completar cada tarea o proyecto
- Cada fase termina con un **proyecto integrador** que debe quedar desplegado y con README
- No avances de fase sin terminar su proyecto integrador

---

## Fase 0 — Preparación del entorno (Semana 1)

**Temas:** herramientas, terminal básica, Git/GitHub

### Tareas
- [ ] Instalar VS Code (extensiones: Prettier, ESLint, Live Server)
- [ ] Instalar Node.js (versión LTS) y verificar con `node -v`
- [ ] Crear cuenta en GitHub y configurar Git (`user.name`, `user.email`)
- [ ] Terminal: `cd`, `ls`, `mkdir`, `rm`
- [ ] Git: `init`, `add`, `commit`, `push`, `clone`

### Mini proyecto
- [ ] **Repo `mi-camino-fullstack`**: aquí documentarás todo tu avance con commits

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

### Proyecto integrador 1
- [ ] **Portfolio personal responsive**: secciones (sobre mí, proyectos, contacto), menú hamburguesa en móvil, desplegado en GitHub Pages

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

### Proyecto integrador 2
- [ ] **Gestor de gastos personales**: ingresos/gastos por categoría, totales con `reduce`, filtros por mes, persistencia en localStorage, gráfica simple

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

### Proyecto integrador 3
- [ ] **Mini Netflix**: home con carruseles por categoría, buscador, página de detalle, favoritos (Context + localStorage), desplegado en Vercel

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
- [ ] **Práctica SQL**: escribir 10 consultas con JOIN sobre un dataset de ejemplo

### Proyecto integrador 4
- [ ] **API REST de biblioteca**: libros + autores + préstamos, PostgreSQL, roles (admin/usuario), validaciones y endpoints documentados en el README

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

### Proyecto final integrador (elige uno)
- [ ] **Gestor de tareas estilo Trello** (tableros, columnas, tarjetas)
- [ ] **Blog con panel de administración**
- [ ] **App de reservas/citas**

Requisitos mínimos del proyecto final:
- [ ] Registro/login con JWT y roles
- [ ] CRUD completo de al menos 2 entidades relacionadas
- [ ] React con rutas protegidas y manejo de estados de carga/error
- [ ] Base de datos PostgreSQL
- [ ] Tests básicos de una parte crítica
- [ ] Desplegado y accesible públicamente
- [ ] README con capturas y explicación técnica

---

## Fase 6 — Preparación para buscar empleo (continua desde la semana 24)

- [ ] Pulir el portfolio (reconstruir el integrador 1 con React)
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
