# Programación y Plataformas Web

# Astro: Desarrollo Web Moderno

<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/astro/astro-original-wordmark.svg" width="80" alt="Astro Logo">
</div>

## Práctica 01 y 02: Instalación, Configuración y Fundamentos de Astro

### Autor

**Denisse Paredes**  
dparedesp5est.ups.edu.ec

---

## Objetivo

Construir el proyecto incremental Astro Campus utilizando Astro como framework moderno para desarrollo web, aplicando configuración inicial, componentes reutilizables, props tipados, renderizado dinámico y navegación entre páginas.

---

## Contexto del Proyecto

Astro Campus es un portal incremental desarrollado durante la materia Programación y Plataformas Web.  

Cada práctica agrega nuevas funcionalidades sobre el mismo proyecto, permitiendo construir progresivamente una aplicación organizada, escalable y moderna utilizando Astro.

---

# Tecnologías Utilizadas

- Astro
- TypeScript
- Node.js
- pnpm
- HTML
- CSS

---

# Práctica 01 — Instalación y Configuración

## Funcionalidades implementadas

- Instalación de Astro
- Creación del proyecto astro-campus
- Configuración de TypeScript strict
- Configuración inicial de Astro
- Ejecución del servidor local
- Build de producción
- Verificación del entorno de desarrollo

---

## Estructura inicial del proyecto

```text
astro-campus/
├── public/
│   └── favicon.svg
├── src/
│   └── pages/
│       └── index.astro
├── astro.config.mjs
├── package.json
├── tsconfig.json
└── pnpm-lock.yaml
```

---

## Comandos utilizados

Crear proyecto:

```bash
pnpm create astro@latest
```

Verificar entorno:

```bash
pnpm astro info
```

Ejecutar servidor:

```bash
pnpm dev
```

Generar build:

```bash
pnpm build
```

Vista previa:

```bash
pnpm preview
```

---

## Validaciones realizadas

- Node.js funcionando correctamente
- pnpm instalado correctamente
- Proyecto creado sin errores
- Servidor local funcionando correctamente
- Sitio accesible desde localhost
- Build de producción generado correctamente

---

# Práctica 02 — Fundamentos de Astro

## Funcionalidades implementadas

- Creación del componente RecursoCard.astro
- Uso de props tipados
- Renderizado dinámico con .map()
- Creación de la página about.astro
- Navegación entre páginas
- Renderizado condicional
- Estilos encapsulados por componente
- Uso de frontmatter

---

## Estructura del proyecto

```text
src/
├── components/
│   └── RecursoCard.astro
└── pages/
    ├── index.astro
    └── about.astro
```

---

## Conceptos aplicados

- Frontmatter en Astro
- Componentes reutilizables
- Props tipados con TypeScript
- Renderizado dinámico
- Renderizado condicional
- Estilos encapsulados

---

## Validaciones realizadas

- Componente RecursoCard funcionando correctamente
- Props tipados funcionando
- Página principal renderizando recursos
- Ruta /about funcionando correctamente
- Verificación sin errores con astro check
- Renderizado condicional funcionando

---

# Ejecución del Proyecto

Instalar dependencias:

```bash
pnpm install
```

Ejecutar proyecto:

```bash
pnpm dev
```

Verificar errores:

```bash
pnpm astro check
```

Generar build de producción:

```bash
pnpm build
```

Vista previa del build:

```bash
pnpm preview
```

---

 